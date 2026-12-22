# Zig 0.17: language changes

## Removed syntax and builtins
```zig
// WRONG (0.17) — array repetition `**` is removed (parse error)
var buf = [_]u8{0} ** 64;
// CORRECT
var buf: [64]u8 = @splat(0);

// WRONG (0.17) — errdefer capture is removed
errdefer |err| log.err("failed: {t}", .{err});
// CORRECT — catch in a wrapper
fn run(job: Job) void {
    runInner(job) catch |err| log.err("failed: {t}", .{err});
}

// WRONG (0.17) — void{} and i0 are removed
const v = void{};
// CORRECT
const v = {};       // i0 → u0
```

Replacing `**` mechanically (all forms below compiled and ran on 0.17.0):
- `[_]T{v} ** N` → `@as([N]T, @splat(v))`; where the result type is known (declaration with a
  type, field, fixed-size parameter) plain `@splat(v)` is enough. Concatenation still works:
  `@as([4]u8, @splat(1)) ++ [_]u8{9}`.
- One repeated byte (`"x" ** 100`) needs no helper: `comptime &@as([100:0]u8, @splat('x'))` is a
  `*const [100:0]u8` (sentinel kept, a valid `++` operand, coerces to `[]const u8`) that points
  at a static constant, so a slice of it returned from a runtime scope does not dangle (probe in
  Debug and ReleaseFast, with a stack clobber between the call and the read). At container level
  drop the `comptime` (error: "redundant comptime keyword in already comptime scope").
- String repetition (`"ab" ** 3`, `line ** n` with a comptime `line`) has no builtin: use a
  comptime helper, and **declare it `inline fn`**. Assign the result from a `comptime` block and
  return a pointer to that constant. Build it with `@splat` of rows plus a `@bitCast`, not with a
  loop that copies into an array `var`: such a loop costs quadratic compile time (see
  zig-gotchas.md, "A comptime loop that writes into an array `var` is quadratic"; the loop
  version took 3.9 / 14.7 / 66 s of Sema for n = 10k / 20k / 40k copies of `"abc"`, this one
  0.05 / 0.07 / 0.09 s, Zig 0.17.0; the same on 0.16.0, so this is old, the removal of `**` just
  makes people write the loop). It needs no eval quota:
  ```zig
  inline fn strRepeat(comptime s: []const u8, comptime n: usize) *const [s.len * n:0]u8 {
      const rep_result = comptime blk: {
          const rows: [n][s.len]u8 = @splat(s[0..s.len].*);
          const flat: [s.len * n]u8 = @bitCast(rows);
          break :blk flat ++ [_:0]u8{};
      };
      return &rep_result;
  }
  ```
  (Run on 0.17.0 in Debug, ReleaseSafe and ReleaseFast: `"x" ++ strRepeat("ab", 3) ++ "y"`
  returned from a `noinline fn` and read after a stack clobber, the sentinel, `n = 0`, an empty
  `s`, 1000 copies, and the `inline for (msgs)` shape below; also in ReleaseSafe on s390x under
  qemu. The sentinel of uniform strings such as `strRepeat("a", 100)`, the case `b23c07e` fixed
  for other comptime arrays, read through a `noinline` function: present on 0.17.0 and 0.17.1
  in all three modes.)
  Write it as `const r = comptime blk: { ...; break :blk f; }; return &r;`, not as
  `comptime { ...; return &f; }`: the latter fails ("function called at runtime cannot return
  value at comptime") when the helper is called from a runtime scope (probe-verified in a
  migration codemod; the first form works from both).
  **Without `inline` it is silently wrong.** A plain `fn` called from a runtime scope (a test
  body, a function with a comptime parameter that is not itself evaluated at comptime) makes
  `"x" ++ s ++ strRepeat("ab", 3) ++ "y"` a runtime concatenation into a stack temporary, and a
  slice of it returned or stored dangles: no error, garbage bytes (found in a real module in
  Debug and ReleaseFast; the minimal probe below reproduces it on 0.17.0 in ReleaseFast, and in
  Debug only when the stack happens to be overwritten). Moving the helper's result into a
  struct-decl static does not help; only `inline` makes the call's result comptime-known. The
  same applies to any helper that returns `*const [N]u8` and is used as an operand of `++`.
  The plain `fn` also has a loud symptom: `inline for (msgs)` over a local
  `const msgs = [_][]const u8{ "", strRepeat("a", 100) }` fails with `unable to evaluate comptime
  expression` / `types must be comptime-known` at the first use of `msg.len` as an array length
  (the migration fixed it with `comptime` on the array declaration). With `inline fn` the same
  code compiled with and without that `comptime` (ten probe shapes in Debug, two of them also in ReleaseSafe; the exact shape above in Debug, ReleaseSafe and ReleaseFast).
  ```zig
  noinline fn wrong() []const u8 { return "x" ++ strRepeatPlainFn("ab", 3) ++ "y"; } // WRONG: dangles
  noinline fn right() []const u8 { return "x" ++ strRepeat("ab", 3) ++ "y"; }        // inline fn
  // ReleaseFast: after any call that uses the stack, wrong() reads "\x00\x00..." and right()
  // still reads "xabababy".
  ```
- A codemod that rewrites `** N` to `@as([N]u8, @splat(x))` is wrong for non-byte element types
  (seen on an array of structs): grep the result for `\[[0-9]+\]u8, @splat\([a-z]` and check
  each hit's real element type.
- Multi-element arrays (`[_]T{ a, b } ** N`): the same shape without the sentinel,
  `fn arrRepeat(comptime T: type, comptime unit: []const T, comptime n: usize) [unit.len * n]T`.
  For integer or float elements use the `@splat`-rows-and-`@bitCast` body above; a
  `@memcpy` loop with `@setEvalBranchQuota` works for any `T` but is quadratic in compile time,
  so keep it for short results. (The `@splat` form was run on 0.17.0 with `u16` and `f32` units in
  Debug and ReleaseFast, and on s390x under qemu.)
- Watch for `@typeInfo(X).@"enum".fields.len` used as the length: it is now
  `.field_names.len`, e.g. `var seen: [@typeInfo(E).@"enum".field_names.len]bool = @splat(false);`
  (a mechanical rewrite that wraps `@splat(false)` in `@as([@typeInfo(E)]bool, …)` yields invalid code).

`@cImport` is removed: translate C headers with the `translate-c` package
(add it with `zig fetch --save` on a pinned ref — a release tag or commit of
https://codeberg.org/ziglang/translate-c, not the moving default branch — then
`@import("translate_c").Translator` in `build.zig`).
Fetching needs the network: ask the user before adding the dependency. Without a dependency:
`b.addTranslateC(.{ .root_source_file = b.path("src/c.h"), .target = target, .optimize = optimize })`
still exists in the 0.17.0 std (`Build.zig`, `Build/Step/TranslateC.zig`; `link_libc` defaults to
true; `.createModule()` gives the module to import) and the toolchain ships the translator
(`lib/compiler/translate-c`). The release notes call it deprecated in favour of the package
(more options, own release cadence); the std source carries no deprecation marker and the
compiler stays silent about it. For a plain header with no extra options it is the route that needs
no network. Compiled and run on 0.17.0 for this skill (a header with a `static inline` function
and a `#define`, imported through `.createModule()`); a migration used it for `sqlite3.h`, where
the first use compiled the translator (about a minute).
`GlobalLinkage` lost `.internal` and `.link_once` (use `.weak`, or simply do not `@export`).

## Enum ↔ integer: `@backingInt` / `@fromBackingInt`
```zig
const Color = enum(u8) { red, green };
// WRONG (0.17) — deprecated (zig fmt rewrites them)
const n = @intFromEnum(c);
// CORRECT
const n = @backingInt(c);                        // also: packed structs/unions with an explicit backing int, tagged unions (the tag)
const c: Color = @fromBackingInt(@intCast(i));   // argument must be exactly the backing type
```
New: `@divCeil(a, b)` (rounds toward +inf) replaces `std.math.divCeil(...) catch unreachable`.

## `@typeInfo` is struct-of-arrays
```zig
// WRONG (0.17) — no .fields / .decls arrays of structs
inline for (@typeInfo(T).@"struct".fields) |f| use(f.name, f.type);

// CORRECT
const info = @typeInfo(T).@"struct";
inline for (info.field_names, info.field_types, 0..) |name, FieldT, i| {
    const attrs = info.field_attrs[i];   // .@"comptime", .@"align", .default_value_ptr
    use(name, FieldT, attrs);
}
```
Cheapest rewrite of an old loop body: keep the body and rebuild the old record per iteration,
`inline for (info.field_names, info.field_types) |f_name, f_type| { const f = .{ .name = f_name, .type = f_type }; ... }`,
or write one private `structFields(T)` shim that returns name/type/attrs and call it where
`.fields` was (both used in migrations of cbor/yaml/protobuf/validation modules; compiled and
tested there, not re-run for this skill).

The same shape everywhere: enum `field_names`/`field_values`/`mode` (was `is_exhaustive`),
fn `param_types`/`param_attrs`/`attrs.@"callconv"`/`attrs.varargs` (`param_types` elements are
`?type`: `null` is an `anytype` parameter, so `Fn.params[i].type` becomes `param_types[i]` with the
same optional type), pointer
`attrs.@"const"`/`@"align"`/`@"volatile"`/`@"allowzero"`/`@"addrspace"`, `decl_names` (plain
strings, so the `.name` of a declaration entry goes) instead of `decls`, `error_set.error_names`. `std.meta.fields` is a compile error; `fieldNames`,
`fieldInfo`, `fieldTypes` are deprecated. `@Type` is gone (since 0.16): build types with `@Int`,
`@Struct`, `@Union`, `@Enum`, `@Pointer`, `@Fn`, `@Tuple`.
