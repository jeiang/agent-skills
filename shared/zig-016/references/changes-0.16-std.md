# Standard library changes in 0.16

## Critical: Networking Removed — `std.net` → `std.Io.net` (0.16)

`std.net` is **completely removed** in 0.16. Replaced by `std.Io.net`, which requires an `Io` instance.

### Accept Loop
```zig
// WRONG (0.15) — std.net removed
const addr = std.net.Address.parseIp4(host, port) catch unreachable;
var server = addr.listen(.{ .reuse_address = true }) catch unreachable;
const conn = server.accept() catch continue;
defer conn.stream.close();

// CORRECT (0.16) — std.Io.net with Io instance
const addr = try std.Io.net.IpAddress.parse(host, port);
var server = try addr.listen(io, .{ .reuse_address = true });
const stream = try server.accept(io); // returns Stream directly, no .stream wrapper
defer stream.close(io);               // close() now takes io
```

### Io Runtime Setup
```zig
// In an executable, take the Io (and gpa) from main:
pub fn main(init: std.process.Init) !void {
    const io = init.io;
    _ = io;
}
// Elsewhere (a library test harness, a C entry point) create one and thread it through:
var threaded: std.Io.Threaded = .init(gpa, .{}); // init takes (gpa, options)
defer threaded.deinit();
const io = threaded.io();
```

### Reading and Writing a Stream
```zig
// Buffered reader/writer over the stream, like files; flush the writer.
var rbuf: [1024]u8 = undefined;
var wbuf: [1024]u8 = undefined;
var reader = stream.reader(io, &rbuf);
var writer = stream.writer(io, &wbuf);
const line = try reader.interface.takeDelimiterExclusive('\n');
try writer.interface.print("echo:{s}\n", .{line});
try writer.interface.flush();

// The raw handle moved: stream.handle → stream.socket.handle
```

### Removed Convenience Functions
```zig
// Connecting: parse an address and connect through Io
const target = try std.Io.net.IpAddress.parse("127.0.0.1", port);
const conn = try target.connect(io, .{ .mode = .stream });
defer conn.close(io);

// std.net.has_unix_sockets → std.Io.net.has_unix_sockets; Unix sockets: std.Io.net.UnixAddress
// std.posix.close/write/connect/socket are gone. Without an Io and already linking libc
// (`.link_libc = true`), std.c.close/write/socket/connect are the fallback.
```

See **[std.net reference](std-net.md)** for complete networking documentation.

## Critical: Time APIs Removed (0.16)

`std.time.timestamp()`, `milliTimestamp()`, `microTimestamp()`, `nanoTimestamp()`,
`std.time.Instant` and `std.time.Timer` are **removed**. Clocks are read through the `Io`:

```zig
// WRONG (0.16) — removed
const secs = std.time.timestamp();
const ms = std.time.milliTimestamp();

// CORRECT — std.Io.Clock
const secs = std.Io.Clock.real.now(io).toSeconds();       // wall clock
const ms = std.Io.Clock.real.now(io).toMilliseconds();
const t0 = std.Io.Clock.awake.now(io);                     // monotonic, for timing
const elapsed = t0.durationTo(std.Io.Clock.awake.now(io)); // Io.Duration
```

`std.time.ns_per_s` and the other unit constants are **still present**. Without an `Io` and
already linking libc, `std.c.clock_gettime(.REALTIME, &ts)` is the fallback (`ts.nsec` is
signed: `@divTrunc`, not `/`). See [std.time reference](std-time.md).

## Critical: Thread Primitives Removed (0.16)

`std.Thread.Mutex`, `std.Thread.Mutex.Recursive`, `std.Thread.Condition`, `std.Thread.RwLock`, `std.Thread.Semaphore`, `std.Thread.Futex`, `std.Thread.Pool`, `std.Thread.WaitGroup`, `std.Thread.ResetEvent`, and `std.Thread.sleep` are **all removed**.

**First choice — you have an `Io` instance:** use `std.Io.Mutex` / `std.Io.Condition` / `std.Io.RwLock` / `std.Io.Semaphore` (each method takes `io: Io`), `io.futexWait`/`io.futexWake` for raw futex ops, and `io.sleep(duration, clock)` instead of `Thread.sleep`.

```zig
// WRONG (0.16)
var mutex: std.Thread.Mutex = .{};
mutex.lock();

// CORRECT — std.Io.Mutex, needs an `io: Io`
var mutex: std.Io.Mutex = .init;
try mutex.lock(io);
defer mutex.unlock(io);
```

**Library code with no `Io` available, on Linux:** build a tiny lock on the raw futex syscall (`std.os.linux.futex`), not libc:

```zig
const FutexLock = struct {
    state: std.atomic.Value(u32) = .init(0), // 0 = unlocked, 1 = locked

    pub fn lock(l: *FutexLock) void {
        while (l.state.swap(1, .acquire) != 0) {
            _ = std.os.linux.futex_4arg(&l.state.raw, .{ .cmd = .WAIT, .private = true }, 1, null);
        }
    }

    pub fn unlock(l: *FutexLock) void {
        l.state.store(0, .release);
        _ = std.os.linux.futex_3arg(&l.state.raw, .{ .cmd = .WAKE, .private = true }, 1);
    }
};
```

**Last resort — code that already links libc, needs to run on non-Linux too:** the POSIX pthread shim:

```zig
const PthreadMutex = struct {
    inner: std.c.pthread_mutex_t = std.c.PTHREAD_MUTEX_INITIALIZER,
    pub fn lock(m: *@This()) void { _ = std.c.pthread_mutex_lock(&m.inner); }
    pub fn unlock(m: *@This()) void { _ = std.c.pthread_mutex_unlock(&m.inner); }
    pub fn tryLock(m: *@This()) bool {
        return @intFromEnum(std.c.pthread_mutex_trylock(&m.inner)) == 0;
    }
};

// std.Thread.sleep → nanosleep (no Io, already linking libc)
fn threadSleep(ns: u64) void {
    const ts = std.c.timespec{
        .sec = @intCast(ns / std.time.ns_per_s),
        .nsec = @intCast(ns % std.time.ns_per_s),
    };
    _ = std.c.nanosleep(&ts, null);
}
```

`std.Thread.spawn` — **unchanged**.

See **[std.Thread reference](std-thread.md)** for complete threading documentation including PthreadCondition.

## Critical: Debug Stderr Changed (0.16)

```zig
// WRONG (0.16) — lockStderrWriter removed
const stderr = std.debug.lockStderrWriter();
defer std.debug.unlockStderr();
try stderr.print("msg\n", .{});

// CORRECT — lockStderr with buffer
var buf: [4096]u8 = undefined;
const held = std.debug.lockStderr(&buf);
defer std.debug.unlockStderr();
try held.file_writer.interface.print("msg\n", .{});
try held.file_writer.interface.flush();
```

## Critical: `std.crypto.random` Removed (0.16)

```zig
// WRONG (0.16) — removed
std.crypto.random.bytes(&nonce);

// CORRECT — through the Io (portable)
try io.randomSecure(&nonce);
```

For the full `std.Random` interface seed `std.Random.DefaultCsprng` from `io.randomSecure`
once. Library code with no `Io` on Linux can call the syscall, but must check it — a failed
or short call leaves the key bytes undefined:

```zig
fn getrandomChecked(buf: []u8) !void {
    const linux = std.os.linux;
    var filled: usize = 0;
    while (filled < buf.len) {
        const rc = linux.getrandom(buf[filled..].ptr, buf.len - filled, 0);
        switch (linux.errno(rc)) {
            .SUCCESS => filled += rc,
            .INTR => continue,
            else => return error.GetRandomFailed,
        }
    }
}
```

`std.posix.getrandom` does not exist. See [std.crypto reference](std-crypto.md).

## Critical: Scoping Rule Tightened (0.16)

Local constants **cannot shadow** module-level `extern` declarations:
```zig
extern "c" fn socket(...) c_int;

fn myConnect() !void {
    // WRONG — "local constant shadows declaration of socket"
    const socket = blk: { ... };

    // CORRECT — use different name
    const sock_fd = blk: { ... };
}
```


## Critical: I/O API Rewrite ("Writergate")

The entire `std.io` API changed. New `std.Io.Writer` and `std.Io.Reader` are **non-generic** with buffer in the interface.

### Writing
```zig
// WRONG - old API
const stdout = std.io.getStdOut().writer();
try stdout.print("Hello\n", .{});

// CORRECT - new API: provide buffer, access .interface, flush
// `io` comes from an `Io` implementation (e.g. `std.Io.Threaded.init(gpa, .{}).io()`)
var buf: [4096]u8 = undefined;
var stdout_writer = std.Io.File.stdout().writer(io, &buf);
const stdout = &stdout_writer.interface;
try stdout.print("Hello\n", .{});
try stdout.flush();  // REQUIRED!
```

**Note (0.16):** `std.fs.File` is gone — file handles are `std.Io.File` now, and `.reader()`/`.writer()` take an `io: Io` argument (`file.writer(io, &buf)`), because the actual read/write syscalls go through the `Io` implementation.

### Reading
```zig
// Reading from file
var buf: [4096]u8 = undefined;
var file_reader = file.reader(io, &buf);
const r = &file_reader.interface;

// Read line by line (takeDelimiter returns null at EOF)
while (try r.takeDelimiter('\n')) |line| {
    // process line (doesn't include '\n')
}

// Read binary data
const header = try r.takeStruct(Header, .little);
const value = try r.takeInt(u32, .big);
```

### Fixed Buffer Writer (no file)
```zig
var buf: [256]u8 = undefined;
var w: std.Io.Writer = .fixed(&buf);
try w.print("Hello {s}", .{"world"});
const result = w.buffered();  // "Hello world"
```

### Fixed Reader (from slice)
```zig
var r: std.Io.Reader = .fixed("hello\nworld");
const line = (try r.takeDelimiter('\n')).?;  // "hello" (returns null at EOF)
```

**Removed:** `BufferedWriter`, `CountingWriter`, `std.io.bufferedWriter()`

**Deprecated:** `GenericWriter`, `GenericReader`, `AnyWriter`, `AnyReader`, `FixedBufferStream`

**New:** `std.Io.Writer`, `std.Io.Reader` - non-generic, buffer in interface

**Replacements:**
- `CountingWriter` -> `std.Io.Writer.Discarding` (has `.fullCount()`)
- `BufferedWriter` -> buffer provided to `.writer(&buf)` call
- Allocating output -> `std.Io.Writer.Allocating`

### `std.io.fixedBufferStream` Removed (0.16)
```zig
// WRONG (0.16) — std.io (lowercase) removed entirely
var buf: [512]u8 = undefined;
var stream = std.io.fixedBufferStream(&buf);
try std.fmt.format(stream.writer(), "{d}", .{value});
const result = stream.getWritten();

// CORRECT — use std.fmt.bufPrint directly
var buf: [512]u8 = undefined;
const result = try std.fmt.bufPrint(&buf, "{d}", .{value});
```

### Vtable Writer Type Changed (0.16)
```zig
// WRONG — *std.io.Writer (lowercase)
fn drain(w: *std.io.Writer) error{WriteFailed}!usize { ... }

// CORRECT — *std.Io.Writer (capital)
fn drain(w: *std.Io.Writer) error{WriteFailed}!usize { ... }
```


## Critical: Format Strings (0.15.x)

`{f}` required to call format methods:
```zig
// WRONG - ambiguous error
std.debug.print("{}", .{std.zig.fmtId("x")});

// CORRECT
std.debug.print("{f}", .{std.zig.fmtId("x")});
```

Format method signature changed:
```zig
// OLD - wrong
pub fn format(self: @This(), comptime fmt: []const u8, opts: std.fmt.FormatOptions, writer: anytype) !void

// NEW - correct
pub fn format(self: @This(), writer: *std.Io.Writer) std.Io.Writer.Error!void
```

