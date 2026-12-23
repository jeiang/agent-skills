# Zig 0.17: build system, optimize modes, incremental compilation

## Build system
```zig
// WRONG (0.17) — build scripts no longer see CLI args
if (b.args) |args| run_cmd.addArgs(args);
// CORRECT
run_cmd.addPassthruArgs();   // forwards `zig build run -- a b c`
```
- `zig build` runs `build.zig` in a separate *configurer* process; a cached *maker* executes the
  graph. The first `zig build` after installing Zig compiles the maker (measured twice: 108 s
  and 115 s; Zig 0.17.0, x86_64 Linux, 8-core machine; once per toolchain and global cache — keep
  `ZIG_GLOBAL_CACHE_DIR` cached in CI; on a developer machine the global cache usually already
  holds the maker from another 0.17 project: a first build of a small project (~4.3k
  lines, Zig 0.17.0, x86_64 Linux) took 5.7 s in total; maker already in the global cache). A script that gives each lane its own
  `ZIG_GLOBAL_CACHE_DIR` pays the maker once per lane. (One exception where separate caches
  help: while 0.16 and 0.17 both fetch packages, see the zig-gotchas.md note on a shared
  global cache.) Later runs skip `build.zig` entirely when the
  configuration key is unchanged (`zig build --help` then took 15 ms, same machine).
- **The configuration is cached, and only declared inputs invalidate it.** The key is the
  `-D`/CLI options, the target and the `build.zig` sources. A `build.zig` that reads a
  directory, a file or an environment variable at configure time keeps the old result after
  that input changes — measured on 0.17.0 with a `build.zig` that counted the entries of a
  directory and read an env var into `b.addOptions()`: adding a file and changing the variable
  were both ignored, silently, and `--cache-poison=disallowed` did not notice (the configurer
  never ran). Declare files and directories with `b.dependOnFileContents` /
  `dependOnDirectoryContents` (or `*Metadata`; the directory form tracks added, removed and
  renamed entries, not their contents, and is not recursive); there is no declaration for environment
  variables — turn them into `-D` options, or call `b.graph.poisonCache()` after reading one
  (configuration then reruns on every invocation). `zig build --cache-poison=poisoned` forces
  one rerun.
- `zig build` rejects (measured, "unrecognized argument"): `--global-cache-dir` (use the
  `ZIG_GLOBAL_CACHE_DIR` environment variable), `--zig-lib-dir` (now `--zig-lib=`, which must
  be the first argument), `--build-runner`, `--verbose-llvm-bc`. New: `--print-configuration`,
  `--cache-poison`, `--listen=-`. `b.cache_root` and `b.graph.global_cache_root` no longer
  exist; a step that needs the local cache directory gets `std.Build.LazyPath.cache_root`.
- `b.build_root` → `b.root` (a `Cache.Path`): use its methods, `b.root.access(io, sub, .{})`,
  `b.root.openDir(io, sub, .{})`, `b.root.openFile(...)` (they join `p.sub_path` themselves).
  `b.root.joinString(gpa, sub)` returns a path that already includes `root_dir`, so passing it
  to `b.root.root_dir.handle` doubles the prefix (`Cache/Path.zig` `joinString` vs `openDir`).
  `LazyPath.getDisplayName()` → `"{f}"`.
  `Cache.Path` has no `readFileAlloc`: a 0.16 `b.build_root.handle.readFileAlloc(io, sub, …)`
  becomes "declare, then read the joined path from `cwd()`" (checked on 0.17.0; editing the
  file reran the configuration):
  ```zig
  b.dependOnFileContents(b.path(sub));
  const full = try b.root.joinString(b.allocator, sub);
  const text = try std.Io.Dir.cwd().readFileAlloc(b.graph.io, full, b.allocator, .limited(1 << 20));
  ```
- `b.dupe(s)` returns `[]const u8` (0.16: `[]u8`): to modify the copy in place
  (`std.mem.replaceScalar`, …) use `b.allocator.dupe(u8, s)`.
- **Custom build steps are gone.** `Step.makeFn`/`Step.init` with a user function no longer
  exist: a `Step` carries a `tag` from the closed `Configuration.Step.Tag` set (`compile`, `run`,
  `fmt`, `write_file`, `check_file`, `options`, …), because the maker executes a serialized
  graph and never calls back into `build.zig`. Anything that was a `makeFn` (repository
  checks, generators, file-walking gates) becomes a **host executable plus a Run step**:
  ```zig
  const gates = b.addExecutable(.{ .name = "gates", .root_module = b.createModule(.{
      .root_source_file = b.path("scripts/gates.zig"),
      .target = b.graph.host,
      .optimize = .safe,
  }) });
  const run = b.addRunArtifact(gates);
  run.addArg("check-changelog");
  run.addPrefixedFileArg("--zig=", b.graph.path(.zig_exe, ""));   // what old code read from `b`
  run.has_side_effects = true;            // never cached: it reads the tree, not declared inputs
  run.setCwd(b.path("."));                // the old make fn ran with the package root as cwd
  b.step("check-changelog", "…").dependOn(&run.step);
  ```
  The tool does all file reads at make time (so they need no `dependOn…Contents`). Data the
  old make fns shared with `build.zig` (module lists, tables) is reachable by making the tool
  import `build.zig` itself as a module (`root_module.addAnonymousImport("build_zig", .{ .root_source_file = b.path("build.zig") })`
  and mark the shared declarations `pub`). A step option like `-Dmodule=x` is forwarded to the
  tool as an argument (`--module=x`). Pass what the old code took from `b` (the `zig` binary,
  the cache directory) as arguments: `b.graph.path(.zig_exe, "")` / `b.graph.path(.local_cache, "")`
  (compiled and run on 0.17.0: the tool receives `--zig=/path/to/zig`, `--cache-dir=./.zig-cache`).
  A child `zig build` started by the tool takes the global cache from `ZIG_GLOBAL_CACHE_DIR`.
- `dependOnDirectoryContents`/`dependOnFileContents` on a path that does not exist fails the
  configuration (`error: configuration failed: FileSystemFailure`, checked): declare the nearest
  existing ancestor directory instead — an added entry then still reruns the configuration —
  and, since the form is not recursive, one declaration per directory you scan.
- Run step args: `addOutputFileArg(name)` → `addOutputFileArg2(name, .{})`, and the same `*Arg2(…,
  .{ .prefix = … })` scheme for artifact, file, directory, output-directory and dep-file args.
- Fmt step `paths`/`exclude_paths` take `b.pathList(&.{ "src", "build.zig" })`.
- Option paths: `addOptionPath` (file), `addOptionPathDirectory`, `addOptionPathUntracked`.
- `b.dependencyLazy(name, args)` returns `error.LazyDependencyNeeded`, so `try` works
  (`lazyDependency` returning `null` is deprecated).
- `b.findProgram` poisons the configure cache (configuration is re-run every time); prefer
  `b.findProgramLazy` (a `LazyPath`, searched only when a step needs it). Declare what
  configuration reads with `b.dependOnFileContents` / `dependOnDirectoryContents`.
- Fetched packages land in `zig-pkg/` in the project (add it to `.gitignore`); `--pkg-path` /
  `ZIG_LOCAL_PKG_DIR` move it; `zig build --fork=<path>` overrides a dependency for one build.
- Overriding the build runner is gone (`--build-runner`); IDEs use `zig build --listen=-`
  (Build Server Protocol). Use ZLS 0.17.0 (released 2026-10-19); some of its build.zig
  integration regressed (see Tooling > ZLS).

## Optimize modes and backends
- **Both spellings work in 0.17, only the old ones in 0.16:** `-OReleaseSafe` / `-Osafe` for
  `zig test`/`build-exe`, `-Doptimize=ReleaseSafe` / `-Doptimize=safe` for `zig build`. A
  script shared by 0.16 and 0.17 toolchains keeps the old names. Exception: `--release=`
  accepts only the new names (`--release=ReleaseSafe` fails). Measured on 0.17.0 with
  `zig test -OReleaseSafe`, `zig build run -Doptimize=ReleaseSafe` and `--release=…`;
  0.16.0 rejects `-Osafe` ("unrecognized optimization mode"). In code, compare against
  `.debug`/`.safe`/`.fast`/`.small`.
- `builtin.mode` prints as `debug`, `safe`, … (`{t}`).
- Debug on x86_64 Linux still uses the self-hosted backend; release modes use LLVM;
  `.use_llvm = true` on a compile step, or `-fllvm`, forces LLVM in Debug (unchanged).
- `zig test` / `zig build-exe` reject `-fformatted-panics` / `-fno-formatted-panics`
  ("unrecognized parameter", measured).

## Incremental compilation
`zig build -fincremental --watch` rebuilds on every save — but only the **self-hosted**
backend compiles incrementally. Measured on a 10-line program in Debug (Zig 0.17.0, x86_64 Linux, 8-core machine):
self-hosted 479 ms for the first build, then 14 ms and 6 ms per edit; with `.use_llvm = true`
every edit was a full 2–3 s rebuild.
For the edit loop (and where ZLS does not resolve an import) run it with the self-hosted backend, e.g.
`zig build -fincremental --watch -Dselfhosted=true` when the build exposes such an option;
test with LLVM. There is no incremental mode without `--watch`.
