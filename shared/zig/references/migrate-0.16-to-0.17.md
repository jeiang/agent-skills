# Moving a 0.16 project to 0.17

## Moving a 0.16 project
1. Pin the toolchain (`minimum_zig_version = "0.17.1"`, CI) and cache the global cache in CI.
   Tell the user before they switch their toolchain that the editor needs ZLS 0.17.0 too, and
   that some imports may not resolve in it (see Tooling > ZLS); `zig build` stays the
   authoritative error source.
   **Check every dependency for a 0.17 line before touching your own code**: compare the
   `build.zig.zon` pin with the upstream's branches and `master`; a dependency whose
   `build.zig` does not configure on 0.17 stops the migration at its first step. Seen in one
   migration: a SQLite wrapper package had no 0.17 line at all, a PostgreSQL client had one only
   on `master` (read the diff before moving the pin). A wrapper around a C library can usually
   be replaced by the C source itself: pin the upstream archive (here the SQLite amalgamation),
   compile it in your own `build.zig` and translate its header with `b.addTranslateC` (see
   "@cImport is removed" in changes-0.17-language.md). From that migration (builds and passes its tests on 0.17.0):
   ```zig
   // build.zig.zon: .sqlite = .{ .url = "https://www.sqlite.org/2025/sqlite-amalgamation-3490200.zip", .hash = … } (the hash `zig fetch --save` prints)
   const amalgamation = b.dependency("sqlite", .{}).path(""); // a plain archive, no build.zig
   const header = b.addTranslateC(.{               // translate the archive's header, never a system one
       .root_source_file = amalgamation.path(b, "sqlite3.h"),
       .target = target,
       .optimize = optimize,
   });
   const lib = b.addLibrary(.{ .name = "sqlite", .linkage = .static, .root_module = b.createModule(.{
       .target = target, .optimize = optimize, .link_libc = true,
   }) });
   lib.root_module.addCSourceFile(.{ .file = amalgamation.path(b, "sqlite3.c"), .flags = &.{"-std=c99"} });
   mod.addImport("sqlite3", header.createModule()); // mod: the Zig module calling the C API (link_libc = true)
   mod.linkLibrary(lib);
   ```
2. Parse first: `zig ast-check` every file — array `**`, `errdefer |e|`, `void{}`, `@cImport`
   stop at the parser.
3. `zig fmt` rewrites `@intFromEnum`/`@enumFromInt`; the rest is by hand: struct-of-arrays
   `@typeInfo`, `@bitCast` into extern structs, optimize-mode comparisons (`builtin.mode ==
   .Debug` → `.debug`; `builtin.cpu`/`.os` need no change), `b.args`, `b.build_root`, custom
   build steps (host tool + Run step), configure-time I/O (declare it), bit_set and zon renames.
4. Audit what still compiles: every `@bitCast` of an array/vector, every `@hasDecl` on a
   private declaration, `containsAtLeastScalar` calls. Deprecated names compile silently and
   no flag lists them: grep for the left column of the "Renamed std" table (a codemod for the
   common ones is below). A `@bitCast`
   between `[N]u8` and an integer that meant "the bytes as they lie in memory" is now a
   logical little-endian cast; replace it by `std.mem.bytesToValue`/`toBytes` (or
   `readInt`/`writeInt` with an explicit endianness) — see "Silent changes".
   Move to 0.17.1, not 0.17.0: 0.17.0 miscompiles every signed-to-narrower-unsigned
   `@intCast`/`std.math.cast` in optimized builds (see "Silent changes", #37131), and the tests
   pass in Debug. Set `.minimum_zig_version = "0.17.1"` (advisory only; a library that relies on
   0.17.1 adds the comptime version check from zig-gotchas.md). Run the suite in an optimized mode too.
   A hot `[N]u8` <-> wider-lane vector or >= 16-byte integer `@bitCast` (not `[4]u8`<->`u32` / `[8]u8`<->`u64`, a single load) also became a byte loop: route it through
   `@Vector(N, u8)` (see zig-gotchas.md, "byte array and wider lanes").
5. Re-measure: constant-time checks and benchmarks (LLVM 22); anything that pins source text
   or a compiler-output digest (ctgrind contexts, hashes of sources) needs regenerating after
   any source change, including the `zig fmt` rewrites. Do not leave the self-hosted backend in
   a test, valgrind or fuzz lane.

Can land on 0.16 first, working on both: `**` → `@splat`, `@bitCast` into extern structs →
`@ptrCast`/`bytesToValue`, array `@bitCast` for memory order → `bytesToValue`/`readInt`,
dropping `std.meta.fields`, `ArrayList` literals → `.empty`. Not
before the switch: removing `try` from `X25519.KeyPair.generateDeterministic` (0.16 still
returns an error union).

Mechanical rewrite of the deprecated-call churn (a migration had about 300 sites, 146 of them
`allocPrint`); the regexes were applied with `sed -E` and each result was checked by a build and
the tests, and the patterns were re-run here on a sample file (every line rewritten as shown):
```bash
# \b is GNU sed (BSD/macOS sed needs another word-boundary spelling). The `fmt.bufPrint ->
# mem.print` rule needs a name `mem` in scope: in a file that only has `const fmt = std.fmt;`
# the result fails to compile, loudly; add `const mem = std.mem;` there.
# allocPrint: the first argument is an identifier, a field access or a no-arg call
s/std\.fmt\.allocPrint\(([A-Za-z_][A-Za-z0-9_.]*(\(\))?),[ ]?/\1.print(/g
s/\bfmt\.bufPrint\(/mem.print(/g
# anchor the mem renames on the `mem.` prefix so a project's own `indexOf` stays alone;
# note findScalarLast, not findLastScalar
s/\bmem\.lastIndexOfScalar\(/mem.findScalarLast(/g
s/\bmem\.lastIndexOf(Any|None|Linear)?\(/mem.findLast\1(/g
s/\bmem\.indexOf(Scalar|ScalarPos|Any|AnyPos|Pos|None|NonePos|PosLinear)?\(/mem.find\1(/g
```
Grep for `allocPrint|bufPrint|indexOf` afterwards for what the patterns miss (`indexOfDiff`,
`indexOfSentinel`, `indexOfMin`... also became `find*`; check each new name exists in `mem.zig`). `dupeZ(u8, X)` → `dupeSentinel(u8, X, 0)`
by a `[^)]*` regex breaks a call whose `X` contains a call (`map.get("A") orelse "b"` puts the
`, 0` inside `get(...)`): it fails to compile, loudly; fix those by hand.
