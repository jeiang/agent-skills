# Zig 0.17: standard library renames

## Renamed std
| 0.16 | 0.17.0 |
|---|---|
| `std.builtin` | `std.lang` (`std.builtin` is a deprecated alias) |
| `std.builtin.OptimizeMode` `.Debug/.ReleaseSafe/.ReleaseFast/.ReleaseSmall` | `std.lang.Optimize` `.debug/.safe/.fast/.small` — `==` against the old names no longer compiles |
| `std.debug.runtime_safety` | `@import("builtin").mode.runtimeSafety()` |
| `std.heap.DebugAllocator`, `GeneralPurposeAllocator` | `std.heap.SafeAllocator` (`.init(backing, .{})`, `deinit()` returns the leak count) |
| `std.heap.stackFallback(n, gpa)` | `std.heap.BufferFirstAllocator.init(&buf, gpa)` |
| `std.fmt.allocPrint(a, f, args)` | `a.print(f, args)` |
| `std.fmt.bufPrint(buf, f, args)` | `std.mem.print(buf, f, args)` |
| `std.mem.indexOf*`, `lastIndexOf*` | `std.mem.find*`, `findLast`, `findScalarLast` |
| `std.fs.path`, `std.fs.max_path_bytes` | `std.Io.Dir.path`, `std.Io.Dir.max_path_bytes` |
| `list.getLast()` / `getLastOrNull()` | `list.last().?` / `list.last()`; new `lastPtr()` |
| `std.bit_set.IntegerBitSet`/`ArrayBitSet`/`StaticBitSet`/`DynamicBitSetUnmanaged` | `Integer`/`Array`/`Static`/`Dynamic`; `.initEmpty()`/`.initFull()` → `.empty`/`.full` (also `std.EnumSet`; `Dynamic.initEmpty(gpa, n)` is unchanged) |
| `std.ArrayListUnmanaged`, `std.AutoArrayHashMapUnmanaged` | `std.ArrayList`, `std.array_hash_map.Auto` |
| `std.zon.parse.fromSliceAlloc(T, gpa, src, &diag, .{})` + `free` | `std.zon.parse.fromSlice(T, .{ .gpa, .arena, .source, .diagnostics })` — result lives in the arena |
| `uri.getHost(&buf)` | `std.Io.net.HostName.fromUri(uri, &buf)` (validates RFC 1123) |
| `std.tar.pipeToFileSystem` | `std.tar.extract` |
| `std.gpu` | `std.spirv` |

**Not moved** (probed on 0.17.0, a common wrong assumption): `@import("builtin").cpu`, `.os`,
`.abi` and `.object_format` still exist next to `.target.cpu` / `.target.os` / `.target.abi` /
`.target.ofmt`, and `@typeInfo(fn).@"fn".return_type` is unchanged. Only the enum members of
`builtin.mode` changed (`.Debug` → `.debug`); a bulk search-and-replace of `builtin.cpu`/`builtin.os`
is wasted work.

Removed or changed without a rename in the table above (each checked in the 0.17.0 std):

| 0.16 | 0.17.0 |
|---|---|
| `std.ascii.indexOfIgnoreCase`, `indexOfIgnoreCasePos`, `indexOfIgnoreCasePosLinear` | `findIgnoreCase`, `findIgnoreCasePos`, `findIgnoreCasePosLinear` (`ascii.zig`). Removed outright, not deprecated: a compile error, although the `std.mem.indexOf*` names still compile as deprecated aliases |
| `std.fmt.bufPrintZ(buf, f, args)` | `std.mem.printSentinel(buf, f, args, 0)` (`std.fmt.bufPrintSentinel` still exists but is deprecated) |
| `allocator.dupeZ(u8, s)` | `allocator.dupeSentinel(u8, s, 0)` (`mem/Allocator.zig` `dupeSentinel`) |
| `std.meta.Int(.unsigned, n)` | builtin `@Int(.unsigned, n)` |
| `std.meta.fields(T)` | compile error: `@typeInfo(T)` (`field_names`, `field_types`, …) |
| `std.meta.fieldNames(T)` | deprecated; returns a slice `[]const [:0]const u8` (not an array), so `a ++ b` of two results needs `comptime`; prefer `@typeInfo(T).@"struct".field_names` |
| `std.meta.declarations(T)` (items with `.name`) | returns the names themselves, `[]const [:0]const u8` |
| `std.builtin.Type.StructField.Attributes` | `std.lang.Type.Struct.FieldAttributes` (`Union.FieldAttributes` likewise) |
| `@typeInfo(E).error_set` (`?[]const Error`, `.name` per error) | `.error_set.error_names`: `?[]const [:0]const u8`, plain strings |
| `os.linux.wait4`/`waitpid(pid, status: *u32, …)` | `status: *i32` — keep a `u32` field and `@bitCast` at the call boundary |
| `std.os.linux.SYS.fstatat64` on x86_64 (`.X64`) | `.newfstatat` (262, `os/linux/syscalls.zig`); the name differs per architecture (e.g. arm/x86 `fstatat64`, aarch64/riscv64 `newfstatat`) — code that spans targets selects with `@hasField(std.os.linux.SYS, "newfstatat")` |
| `std.elf.Elf64_Phdr` (`p_type`, `p_offset`, `p_vaddr`, …) | `std.elf.Elf64.Phdr` / `std.elf.ElfN.Phdr` with unprefixed fields `type` (enum `std.elf.PT`: `switch (ph.type) { .LOAD, .DYNAMIC => … }`), `offset`, `vaddr`, `paddr`, `filesz`, `memsz`, `flags`, `align`; `std.elf.AT.SYSINFO_EHDR` |
| `Io.VTable.netRead` / `netSend` / `netWrite` | one `vtable.operate(userdata, Operation)`; a test double that wraps a real `Io` overrides `operate`, switches on `.net_read` (`operate` also carries `.net_send` and `.net_write`, `Io.zig` `Operation`), and forwards the rest. `netClose` now takes `[]const net.Socket` (`Io.zig` VTable). `NetRead.Error` has `ConnectionTimedOut` and no `Timeout`: a fake `Io` that maps its own `Timeout` must rename it. A wrapper that builds its vtable by copying a base and overriding every entry whose *name* matches a declaration of its own keeps compiling when std folds an entry away, and the override is then never installed: socket reads and writes silently go to the base backend (seen in a uring `Io` after the fold). Make an unmatched override name a compile error (std-io.md, "Wrapping an Io") |

`std.ArrayList` gained a `pointer_stability` field (a debug lock behind `lockPointers()` /
`unlockPointers()`): a hand-written literal `.{ .items = &.{}, .capacity = 0 }` no longer
compiles — use `.empty` or `.initBuffer(&buf)`.

Deprecated names still compile silently (the compiler prints nothing about them), and neither `zig build`, `zig test` nor any
flag lists them (`--help` of both checked). To find them in a project, grep for the left column
of the tables above and for the names the deprecation bullets mention, e.g.
`rg -n 'indexOf|lastIndexOf|allocPrint|bufPrint|ArrayListUnmanaged|std\.builtin|DebugAllocator|\.getLast|@intFromEnum|@enumFromInt' src build.zig`
(a suggestion built from the table — extend it). `zig fmt` 0.17 rewrites `@intFromEnum(x)` to
`@backingInt(x)` and `@enumFromInt(x)` to `@fromBackingInt(@intCast(x))` in every file it
formats (checked on a probe file): format only the files you mean to change, or expect a diff
in every file that contains them (and, in a repository that pins source digests, new digests).
