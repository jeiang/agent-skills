# Zig 0.17: silent changes

## Silent changes (compile, behave differently)
- **`@bitCast` reinterprets logical bits.** Arrays and vectors now behave as little-endian on
  every target. A cast of an `extern struct`/`extern union` — from it or to it — is a
  **compile error**: for type punning use `@ptrCast` (`const p: *align(1) const u16 = @ptrCast(&bytes);`),
  an extern union, or, for bytes into a C struct,
  `std.mem.bytesToValue(sockaddr.in, bytes[0..@sizeOf(sockaddr.in)])` (a copy; `bytesAsValue`
  gives a pointer), where `sockaddr` is `std.os.linux.sockaddr` in pure-Linux code without libc
  (`std.posix.sockaddr` is libc's type when libc is linked, the Linux one otherwise).
  A `[N]u8` ↔ integer `@bitCast` that meant "the bytes as they lie in memory" (a network-order
  address in a `u32` field such as `sockaddr.in.addr`, a kernel-ABI word) now is a logical
  little-endian cast and changes value on a big-endian target. The memory-order spelling,
  same result as 0.16 on every target: `std.mem.bytesToValue(u32, &bytes)` /
  `std.mem.toBytes(x)` (a `[4]u8` copy); when the byte order is a protocol fact rather than
  "whatever memory has", `std.mem.readInt(u32, &bytes, .big)` / `std.mem.writeInt(u32, &bytes, x, .big)`.
  Code that byte-swapped on big-endian *before* an array↔vector/integer `@bitCast` (to make the
  cast see memory order) now swaps twice: remove the swap. Run-verified in a migration on
  s390x under qemu (ReleaseSafe, module test suites): a ChaCha20-Poly1305 implementation passed
  27 of 55 tests with the old big-endian swap and 49 of 55 after dropping it (the same count as
  on 0.16), and a sealed-box module went from 3 failures to the 0.16 result (38 of 43) the same
  way. The rule matches the language reference (earlier elements in less significant bits on
  every target); a mips probe agreed. Test on a big-endian target, e.g. s390x under qemu.
- **A word that must appear in big-endian order inside a `[N]u8`** (a TLS/AEAD nonce, a
  sequence number in an AAD) is `@as([8]u8, @bitCast(@byteSwap(x)))` with an **unconditional**
  swap: the array side of the cast is little-endian on every target, so a
  *conditional* swap (swap only on a little-endian host) is right on one endianness and wrong on
  the other, and a bare `@bitCast(x)` gives little-endian bytes everywhere. `std.crypto.tls.Client` does exactly this
  (`crypto/tls/Client.zig:374,414,790,1103`: `pad ++ @as([8]u8, @bitCast(@byteSwap(seq)))`). Six
  nonce sites in one migration needed this fix. `std.mem.writeInt(u64, &out, x, .big)` says the
  same thing without the cast.
  ```zig
  // WRONG (0.17): conditional swap keyed on the host, or a bare cast of a "big()" helper
  const be: [8]u8 = @bitCast(if (builtin.cpu.arch.endian() == .little) @byteSwap(x) else x);
  // RIGHT: logical little-endian cast of the byte-swapped value, on every target
  const be: [8]u8 = @bitCast(@byteSwap(x));
  ```
- **`@bitCast` of a `@Vector(n, bool)` to an integer: lane i is bit i on every target.** 0.16
  big-endian code needed `@bitReverse` after it (a match-mask extraction); remove it. Checked at
  comptime on x86_64 and mips-linux-musl with a negative control, and a mask-extraction routine
  ran correctly on s390x under qemu (migration observations).
- **A `@bitCast` between `[N]u8` (N > 8) and a type with a different element size is a
  per-byte loop in 0.17, and above 64 bits LLVM cannot fold it back (open, see #36256).** It
  hits `u128`/`u96`/`u192`/`u256`/`u48` ↔ bytes, so every `std.mem.readInt`/`writeInt` of those
  widths (both endians), and `[4]u32`, `[2]u64`, `[8]u64`, `@Vector(4, u32)`, `@Vector(2, u64)`
  ↔ bytes. ReleaseFast x86_64, instructions per function 0.16 → 0.17: `readInt(u128, p, .big)`
  7 → 52, `writeInt(u128, …)` 6 → 62, `[16]u8` → `[4]u32` 6 → 75, `[64]u8` → `[16]u32` 9 → 168.
  `readInt(u48)` (6 bytes) takes 23 instructions against 6 for `u64` (on 0.17.0 and 0.17.1). Not
  hit: 8/16/32/64-bit integers, same-element-size casts (`[16]u8` ↔ `@Vector(16, u8)`, `[4]u32` ↔
  `@Vector(4, u32)`), pointer casts. The std code pays too: `std.crypto.core.modes.ctr` writes
  each counter with `writeInt(u128, …)` and GHASH uses `u128` casts, so on 0.17
  `aes_gcm.Aes128Gcm` takes 2.6x and `onetimeauth.Ghash` 2.4x the cycles of 0.16 (16 KiB
  messages), `base64.standard.Encoder` 1.33x; SHA-2 and BLAKE2 are unchanged. Workaround with
  identical bytes: go through a pointer, which LLVM keeps as one load/store (for a byte array
  to wider lanes, the `@Vector(N, u8)` route in zig-gotchas.md "byte array and wider lanes" also
  works: `[16]u8` → `@Vector(16, u8)` → `@Vector(2, u64)` is 5 instructions on 0.17.0 and 0.17.1). Re-measured on
  0.17.1: `readInt(u128)` 52, unchanged (#36256 is still open):
  ```zig
  // SLOW on 0.17 in a hot loop: ~60 instructions
  std.mem.writeInt(u128, buf[0..16], ctr, .big);
  // RIGHT: one byte swap + one unaligned store
  @as(*align(1) u128, @ptrCast(buf[0..16])).* = std.mem.nativeToBig(u128, ctr);
  const v = std.mem.bigToNative(u128, @as(*align(1) const u128, @ptrCast(buf[0..16])).*);
  ```
  Only worth it where the cast runs per block or per element; one conversion per operation costs
  a few dozen instructions. To find every such cast with its call site, scan the Debug LLVM IR
  (`zig test -ODebug -fllvm -fno-emit-bin -femit-llvm-ir=x.ll …`) for `zext i8 … to iN` /
  `trunc iN … to i8` with N > 64 and follow each `!dbg` through its `inlinedAt` chain.
- **0.17.0 only (fixed in 0.17.1): `@intCast` / `std.math.cast` from a signed integer to a
  narrower *unsigned* one is miscompiled in optimized builds (#37131).** On 0.17.1 the shape
  below returns 2 in every mode (run for this skill); a project that must still build with
  0.17.0 needs the spelling below; one that drops it must refuse 0.17.0 with a comptime
  `builtin.zig_version` check (`minimum_zig_version` is not enforced by Zig; recipe in
  zig-gotchas.md). On 0.17.0 the
  frontend emits LLVM `trunc nsw` (it should be `nuw`), so every value in the upper half of
  the destination range (`0x8000_0000..0xFFFF_FFFF` for `u32`) is poison and LLVM may delete
  any check that depends on it. Debug is unaffected, so the tests pass there. Whether an
  optimized build exploits it depends on inlining and layout: the IR is `trunc nsw` in every
  mode, and a test that does not fail proves nothing. Reproduced on 0.17.0 with
  `noinline fn f(eb: i64) u32 { if (eb < 0 or eb > 0xFFFF_FFFF) return 1; const v: u32 = @intCast(eb); if (v > 0x7FFF_FFFF) return 2; return 0; }`
  called with `eb = 0xFFFF_FFFF` passed through `std.mem.doNotOptimizeAway(&y)`: 2 in Debug,
  0 in ReleaseSafe and ReleaseFast (a plain `var x: i64 = 0xFFFF_FFFF; _ = &x;` argument did not
  fail; an `export fn` build shows the branch folded away in the optimized IR). A real case:
  an SNMP anti-replay range check on a decoded engine-boots value was folded away.
  **Keep the range check in every spelling:** `@intCast` of a negative `i64` to `u64` is
  illegal behaviour (a panic in safe builds, a wrong value in ReleaseFast), so the cast to the
  same-width unsigned type needs its own check. Safe spelling, checked in Debug, ReleaseSafe
  and ReleaseFast: `const w = std.math.cast(u64, x) orelse return error.OutOfRange; const v = std.math.cast(u32, w) orelse return error.OutOfRange;`
  (or `if (x < 0 or x > std.math.maxInt(u32)) return error.OutOfRange;` first, then
  `const w: u64 = @intCast(x); const v: u32 = @intCast(w);`, or
  `@truncate(@as(u64, @bitCast(x)))` after the same check). Unsigned to narrower unsigned,
  and signed to narrower signed, are fine. Details, the cast-shape table and the places std
  itself is hit: zig-gotchas.md.
- **`@hasDecl` sees only `pub` declarations**, also from inside the same file. This also hits
  option declarations a *consumer* supplies and a library probes (`@hasDecl(Root, "my_options")`,
  optional methods on a user-supplied type): without `pub` the probe is silently `false` and
  the library takes its default path. `rg '@hasDecl'` over the library lists the probes; make
  the declarations the probe looks for `pub` in tests and docs (a non-`pub` method that is
  then *called* is a compile error instead).
- **`std.mem.containsAtLeastScalar(T, list, element, minimum)`** — `element` and `minimum`
  swapped places; old calls with an integer element still compile.
- **`std.testing.allocator` is a `SafeAllocator`**, fresh for every test: it hands a large
  allocation and every emptied 8 KiB bucket back to `page_allocator`, so a loop of
  alloc/free pairs stays flat (probe on 0.17.0, 2 000 000 x 64 B in one test: RSS 700 -> 708 KiB
  in ReleaseSafe, 4524 -> 4584 KiB in Debug). Slots inside a bucket are never reused, though, so
  long-lived small allocations interleaved with short-lived ones pin whole buckets (same probe,
  1 in 64 kept: 195 KiB live, RSS 748 -> 14988 KiB). It checks writes after
  free in every mode, records allocation stack traces only in Debug, and a leak fails the test
  in every mode, ReleaseFast included. In a loop that runs thousands of seeds/iterations in one
  test (fuzz and property drivers) giving each iteration its own allocator is still useful, for
  leak attribution per iteration and to drop pinned buckets between iterations:
  `var sa = std.heap.SafeAllocator.init(gpa, .{ .stack_trace_frames = 0 }); defer _ = sa.deinitLog(false);`
  (`deinit()` returns the leak count and logs; `deinitLog(false)` is silent — `SafeAllocator.zig`
  `init`/`deinit`/`deinitLog`), and turn a non-zero leak count into the iteration's failure.
  `SafeAllocator` also resizes in place on `remap`, so a `std.testing.FailingAllocator` test
  that pins `fail_index` can see fewer allocations than in 0.16 (seen in a migration: a
  `fail_index = 2` was never reached because `toOwnedSlice` no longer allocated a second
  time; `1` hit the intended allocation): re-derive the index from `alloc_index` of a clean
  run instead of copying the old number.
