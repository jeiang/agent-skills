---
name: zig
description: "Zig 0.17.x patterns checked against the standard library. Use for Zig code, build.zig, build.zig.zon, or comptime. For Zig 0.16 projects use zig-016."
license: MIT
metadata:
  version: "0.17.1"
  language: "zig"
  category: "programming-language"
  compatibility:
    - claude-code
    - opencode
    - codex
---

# Zig Language Reference (v0.17.1)

Zig evolves rapidly. Training data contains outdated patterns that cause compilation errors. This skill documents breaking changes and correct modern patterns.

**Version coverage:** 0.17.1 (current; 0.17.0 differences are marked "0.17.0 only") with migration notes from 0.16, 0.15.x and 0.14.x. For a Zig 0.16 project, load `zig-016` instead; with no version specified, use this latest stable skill.

## Design Principles

### Type-First Development
Define types and function signatures before implementation. Let the compiler guide completeness:
1. Define data structures (structs, unions, error sets)
2. Define function signatures (parameters, return types, error unions)
3. Implement to satisfy types
4. Validate at compile-time

### Make Illegal States Unrepresentable
Use Zig's type system to prevent invalid states at compile time:
- **Tagged unions** over structs with optional fields — prevent impossible state combinations
- **Explicit error sets** over `anyerror` — document exactly which failures can occur
- **Distinct types** via `enum(u64) { _ }` — prevent mixing up IDs (user_id vs order_id)
- **Comptime validation** with `@compileError()` — catch invalid configurations at build time

### Module Structure
Larger cohesive files are idiomatic in Zig. Keep related code together — tests alongside implementation, comptime generics at file scope, visibility controlled by `pub`. Split files only for genuinely separate concerns. The std library demonstrates this with files like `std/mem.zig` containing thousands of cohesive lines.

### Memory Ownership
- Pass allocators explicitly — never use global state for allocation
- Use `defer` immediately after acquiring a resource — cleanup next to acquisition
- Name allocators by contract: `gpa` (caller must free), `arena` (bulk-free at boundary), `scratch` (never escapes)
- Prefer `const` over `var` — immutability signals intent and enables optimizations
- Prefer slices over raw pointers — bounds safety

## Breaking Changes

Every file here describes 0.17.1 unless a passage is marked as old. Statements "measured/run on
0.17.0" were taken before 0.17.1 and kept after reviewing the 0.17.0 → 0.17.1 std diff. Check the
project's toolchain first (`zig version`, `minimum_zig_version` in `build.zig.zon`): a
0.16 project needs the 0.16 skill, not these spellings.

A compile error announces itself, and Quick Fixes below maps the common ones to their fix. Read
the file for what you are about to touch:

| Read | Before you | Sections |
|---|---|---|
| **[changes-0.17-silent.md](references/changes-0.17-silent.md)** | write or keep a `@bitCast` between arrays, vectors, and integers, a byte-order swap, `@hasDecl`, `containsAtLeastScalar`, or a test that counts allocations; support 0.17.0; or cut a release. These changes compile and behave differently | Silent changes |
| [changes-0.17-language.md](references/changes-0.17-language.md) | repeat an array or a string, capture in `errdefer`, translate a C header, convert an enum, or read `@typeInfo` | Removed syntax and builtins; Enum ↔ integer; `@typeInfo` is struct-of-arrays |
| [changes-0.17-std.md](references/changes-0.17-std.md) | call a std function you know from 0.16 or earlier | Renamed std |
| [changes-0.17-build.md](references/changes-0.17-build.md) | edit `build.zig`, choose an optimize mode or backend, or set up an incremental build | Build system; Custom build steps; Optimize modes and backends; Incremental compilation |
| [migrate-0.16-to-0.17.md](references/migrate-0.16-to-0.17.md) | move a 0.16 project to 0.17 | Moving a 0.16 project |
| [changes-0.14-to-0.16.md](references/changes-0.14-to-0.16.md) | use containers, readers and writers, networking, time, threads, randomness, HTTP, a child process, or format strings, unless the project's own code already shows the current form | Removed Features; `std.net` → `std.Io.net`; Time; Thread Primitives; Debug Stderr; `std.crypto.random`; Scoping Rule; I/O API Rewrite (Writergate); Build System (0.15.x); Container Initialization; Naming Changes; Process API; Format Strings; Decl Literals; Labeled Switch; HTTP API |
| [tooling.md](references/tooling.md) | set up an editor, or run several Zig versions | Tooling: ZLS, zigup, anyzig; Learning Resources |

## Quick Fixes

| Error | Fix |
|-------|-----|
| `no field 'root_source_file'` | Use `root_module = b.createModule(.{...})` |
| `'std.net' has no member 'Stream'` | Networking moved: use `std.Io.net.Stream` (0.16) |
| `'std.net' has no member 'Address'` | Use `std.Io.net.IpAddress.parse(host, port)` (0.16) |
| `no field 'addIncludePath' in 'Compile'` | Methods moved: `lib.root_module.addIncludePath(...)` (0.16) |
| `'timestamp' not found in 'std.time'` | Removed (0.16): `std.Io.Clock.real.now(io)` (wall) / `.awake` (monotonic) |
| `'Mutex' not found in 'std.Thread'` | Removed: use `std.Io.Mutex` (needs `Io`); no `Io`: raw futex on Linux, POSIX `PthreadMutex` shim as last resort (0.16) |
| `'random' not found in 'std.crypto'` | Removed (0.16): `io.randomSecure(&buf)`; without an `Io`, `std.os.linux.getrandom` |
| `'lockStderrWriter' not found` | Renamed: use `std.debug.lockStderr(&buf)` (0.16) |
| `local constant shadows declaration` | 0.16 forbids local names matching module-level `extern fn` — rename local |
| `signed integer division` | Use `@divTrunc(a, b)` (or `@divFloor`) not `a / b` for signed integers |
| `no field 'close' in 'posix'` | `std.posix.close` removed (0.16): close through the owning `Io` type (`file.close(io)`, `stream.close(io)`); a raw fd with libc linked: `_ = std.c.close(fd)` |
| `use of undefined value` | Arithmetic on `undefined` is now illegal — initialize explicitly |
| `type 'f32' cannot represent integer` | Use float literal: `123_456_789.0` not `123_456_789` |
| `ambiguous reference` (note: `also declared here`) | a declaration inside a struct has the same name as a file-level or outer declaration the struct body also refers to; rename one (seen on 0.17.0 after a migration added a decl whose name an outer one already had) |
| `ambiguous format string` | Use `{f}` for format methods |
| `no field 'append'` on ArrayList | Pass allocator: `list.append(allocator, val)` (unmanaged default) |
| `expected 2 arguments, found 1` on ArrayList | Add allocator param: `.append(allocator, val)`, `.deinit(allocator)` |
| `BoundedArray` not found | Use `std.ArrayList(T).initBuffer(&buf)` |
| `GenericWriter`/`GenericReader` | Use `std.Io.Writer`/`std.Io.Reader` |
| missing `.flush()` — no output | Always call `try writer.flush()` after writing |
| `enum has no member named 'Struct'` | `@typeInfo` fields now lowercase: `.@"struct"`, `.slice`, `.int` |
| `no field named 'encode'` on base64 | Use `std.base64.standard.Encoder.encode()` |
| `no field named 'open'` on HTTP | Use `client.request()` or `client.fetch()` |
| `expected error union, found Signature` | `Ed25519.Signature.fromBytes()` doesn't return error — remove `try` |
| `addSharedLibrary` not found | Use `b.addLibrary(.{ .linkage = .dynamic, ... })` |
| `binary operator '*' has whitespace on one side` at `} ** n` | Array `**` removed (0.17): `const a: [n]T = @splat(x);` |
| `expected block or expression, found '\|'` after `errdefer` | errdefer capture removed (0.17): catch in a wrapper function |
| `invalid builtin function: '@cImport'` | Removed (0.17): `translate-c` package, `Translator.init` in build.zig |
| `no field named 'fields' in struct 'lang.Type.Struct'` | SoA type info (0.17): `field_names`, `field_types`, `field_attrs` |
| `cannot @bitCast from '<extern struct>'` | 0.17: `@ptrCast` to `*align(1) const T`, or an extern union |
| `cannot @bitCast to '<extern struct>'` (bytes into a C struct, e.g. `os.linux.sockaddr.in`) | 0.17: `std.mem.bytesToValue(T, bytes[0..@sizeOf(T)])` (copy) or `std.mem.bytesAsValue` (pointer) |
| `struct 'fmt' has no member named 'bufPrintZ'` | 0.17: `std.mem.printSentinel(buf, fmt, args, 0)` |
| `no field or member function named 'dupeZ' in 'mem.Allocator'` | 0.17: `allocator.dupeSentinel(u8, s, 0)` |
| `struct 'meta' has no member named 'Int'` | 0.17: builtin `@Int(.unsigned, n)` |
| `deprecated in favor of @typeInfo` at `std.meta.fields` | 0.17: `@typeInfo(T).@"struct".field_names` / `field_types` |
| `error: configuration failed: FileSystemFailure` | 0.17: `dependOn…Contents` on a path that does not exist — declare the nearest existing ancestor |
| `no field named 'args' in struct 'Build'` | 0.17: `run_cmd.addPassthruArgs()` |
| `no field named 'build_root' in struct 'Build'` | 0.17: `b.root` (a `Cache.Path`) |
| `expected type '[]u8', found '[]const u8'` on `b.dupe(...)` | 0.17: `b.dupe` returns `[]const u8`; a mutable copy is `b.allocator.dupe(u8, s)` |
| `no field named 'ReleaseFast' in enum 'lang.Optimize'` | 0.17: `.debug`, `.safe`, `.fast`, `.small` |
| `'zon.parse' has no member named 'fromSliceAlloc'` | 0.17: `std.zon.parse.fromSlice(T, .{ .gpa, .arena, .source, .diagnostics })` |
| `missing struct field: pointer_stability` | 0.17 ArrayList: initialize with `.empty`, not a field literal |
| `expected error union type, found '...X25519.KeyPair'` | 0.17: it no longer fails — drop the `try` (`X25519.recoverPublicKey` likewise returns a plain `[32]u8`: `crypto/25519/x25519.zig:35,65`). Generic code over several DH types that still `try`s a call that may now be infallible: `try @as(anyerror!KeyPair, KP.generateDeterministic(seed))` |

## Verification Workflow

After writing or modifying Zig code, verify with this sequence:
1. `zig build` — catch compilation errors, match against Quick Fixes above
2. `zig build test` — run unit tests (Debug: self-hosted backend on x86_64 Linux unless the
   build sets `.use_llvm = true`, see below)
3. Before a release: `zig build test -Doptimize=ReleaseSafe` and `-Doptimize=ReleaseFast` —
   ReleaseSafe keeps the safety checks with the optimizer on; ReleaseFast turns them off and
   shows bugs that exist only in optimized code (inlining, inline-asm constraints, reads of
   `undefined`)

**Development speed tips:**
- `zig build --watch -fincremental` — incremental compilation, rebuilds on file change (0.17:
  works for most x86_64-linux projects)
- Debug on x86_64 Linux uses the self-hosted backend: 2–6x faster to compile than LLVM, but
  its code runs 2–3x slower (measured on 0.16.0, see gotchas). Use it for the edit loop and LLVM (`-fllvm`, `.use_llvm = true`)
  for test runs — see [gotchas](references/zig-gotchas.md), "Two backends"

## Common Pitfalls

- **Forgetting `defer`/`errdefer` cleanup** — place cleanup immediately after resource acquisition
- **Using `anyerror` instead of specific error sets** — explicit sets document failure modes
- **Ignoring error unions** — handle or propagate, never discard
- **Missing `errdefer` after allocations in multi-step init** — partial construction leaks
- **Expecting comptime side effects** — comptime code is evaluated lazily
- **Unhandled integer overflow** — Zig traps on overflow in debug builds
- **Missing null terminators for C strings** — use `:0` sentinel slices: `[:0]const u8`
- **Using `anytype` when `comptime T: type` works** — explicit types produce clearer errors
- **Scoped loggers**: always define per-module `const log = std.log.scoped(.my_module);` for filterable logging

## Language References

Load these references when working with core language features:

### Code Style
- **[Style Guide](references/style-guide.md)** - Official Zig naming conventions (TitleCase types, camelCase functions, snake_case variables), whitespace rules, doc comment guidance, redundancy avoidance, `zig fmt`

### Language Basics & Built-ins
- **[Language Basics](references/language.md)** - Core language: types, control flow (if/while/for/switch), error handling (try/catch/errdefer), optionals, structs, enums, unions, pointers, slices, comptime, functions
- **[Built-in Functions](references/builtins.md)** - All `@` built-ins: type casts (@intCast, @bitCast, @ptrCast), arithmetic (@addWithOverflow, @divExact), bit ops (@clz, @popCount), memory (@memcpy, @sizeOf), atomics (@atomicRmw, @cmpxchgWeak), introspection (@typeInfo, @TypeOf, @hasDecl), SIMD (@Vector, @splat, @reduce), exports (@export; @cImport is removed in 0.17, see the translate-c package)

## Standard Library References

Load these references when working with specific modules. The installed source answers what they leave
open: `zig env` prints its `std_dir`, and a language-server tool finds a declaration there by name (in pi,
`read` with `symbol`, or `lsp` `symbols`).

### Memory & Slices
- **[std.mem](references/std-mem.md)** - Slice search/compare, split/tokenize, alignment, endianness, byte conversion

### Text & Encoding
- **[std.fmt](references/std-fmt.md)** - Format strings, integer/float parsing, hex encoding, custom formatters, `{f}` specifier (0.15.x)
- **[std.ascii](references/std-ascii.md)** - ASCII character classification (isAlpha, isDigit), case conversion, case-insensitive comparison
- **[std.unicode](references/std-unicode.md)** - UTF-8/UTF-16 encoding/decoding, codepoint iteration, validation, WTF-8 for Windows
- **[std.base64](references/std-base64.md)** - Base64 encoding/decoding (standard, URL-safe, with/without padding)

### Math & Random
- **[std.math](references/std-math.md)** - Floating-point ops, trig, overflow-checked arithmetic, constants, complex numbers, big integers
- **[std.Random](references/std-random.md)** - PRNGs (Xoshiro256, Pcg), CSPRNGs (ChaCha), random integers/floats/booleans, shuffle, distributions
- **[std.hash](references/std-hash.md)** - Non-cryptographic hash functions (Wyhash, XxHash, FNV, Murmur, CityHash), checksums (CRC32, Adler32), auto-hashing

### SIMD & Vectorization
- **[std.simd](references/std-simd.md)** - SIMD vector utilities: optimal vector length, iota/repeat/join/interlace patterns, element shifting/rotation, parallel searching, prefix scans, branchless selection

### Time & Timing
- **[std.time](references/std-time.md)** - Io.Clock timestamps and durations (Instant/Timer are gone), epoch conversions, calendar utilities (year/month/day), time unit constants
- **[std.Tz](references/std-tz.md)** - TZif timezone database parsing (RFC 8536), UTC offsets, DST rules, timezone abbreviations, leap seconds

### Sorting & Searching
- **[std.sort](references/std-sort.md)** - Sorting algorithms (pdq, block, heap, insertion), binary search, min/max

### Core Data Structures
- **[std.ArrayList](references/std-arraylist.md)** - Dynamic arrays, vectors, BoundedArray replacement
- **[std.HashMap / AutoHashMap](references/std-hashmap.md)** - Hash maps, string maps, ordered maps
- **[std.ArrayHashMap](references/std-array-hash-map.md)** - Insertion-order preserving hash map, array-style key/value access
- **[std.MultiArrayList](references/std-multi-array-list.md)** - Struct-of-arrays for cache-efficient struct storage
- **[std.SegmentedList](references/std-segmented-list.md)** - Removed in 0.16 (historical technique page): stable pointers, arena-friendly, non-copyable types
- **[std.DoublyLinkedList / SinglyLinkedList](references/std-linked-list.md)** - Intrusive linked lists, O(1) insert/remove
- **[std.PriorityQueue](references/std-priority-queue.md)** - Binary heap, min/max extraction, task scheduling
- **[std.PriorityDequeue](references/std-priority-dequeue.md)** - Min-max heap, double-ended priority extraction
- **[std.Treap](references/std-treap.md)** - Self-balancing BST, ordered keys, min/max/predecessor
- **[std.bit_set](references/std-bit-set.md)** - Bit sets (Static, Dynamic, Integer, Array), set operations, iteration
- **[std.BufMap / BufSet](references/std-buf-map.md)** - String-owning maps and sets, automatic key/value memory management
- **[std.StaticStringMap](references/std-static-string-map.md)** - Compile-time optimized string lookup, perfect hash for keywords
- **[std.enums](references/std-enums.md)** - EnumSet, EnumMap, EnumArray: bit-backed enum collections

### Allocators
- **[std.heap](references/std-allocators.md)** - Allocator selection guide, ArenaAllocator, SafeAllocator, FixedBufferAllocator, MemoryPool, SmpAllocator, BufferFirstAllocator, custom allocator implementation

### I/O & Files
- **[std.io](references/std-io.md)** - Reader/Writer API (introduced 0.15, valid in 0.17): buffered I/O, streaming, binary data, format strings
- **[std.fs](references/std-fs.md)** - File system: files, directories, iteration, atomic writes, paths
- **[std.tar](references/std-tar.md)** - Tar archive reading/writing, extraction, POSIX ustar, GNU/pax extensions
- **[std.zip](references/std-zip.md)** - ZIP archive reading/extraction, ZIP64 support, store/deflate compression
- **[std.compress](references/std-compress.md)** - Compression: DEFLATE (gzip, zlib), Zstandard, LZMA, LZMA2, XZ decompression/compression

### Networking
- **[std.http](references/std-http.md)** - HTTP client/server, TLS (std TLS does not check that an issuer is a CA: pin the certificate), connection pooling, compression, WebSocket
- **[std.net](references/std-net.md)** - std.net → std.Io.net migration: TCP and Unix sockets, address parsing, connecting by host name, stream I/O
- **[std.Uri](references/std-uri.md)** - URI parsing/formatting (RFC 3986), percent-encoding/decoding, relative URI resolution

### Process Management
- **[std.process](references/std-process.md)** - Child process spawning, environment variables, argument parsing, exec

### OS-Specific APIs
- **[std.os](references/std-os.md)** - OS-specific APIs: Linux syscalls, io_uring, Windows NT APIs, WASI, direct platform access
- **[std.c](references/std-c.md)** - C ABI types and libc bindings: platform-specific types (fd_t, pid_t, timespec), errno values, socket/signal/memory types, fcntl/open flags, FFI with C libraries

### Concurrency
- **[std.Thread](references/std-thread.md)** - `Thread.spawn` and utilities; Io.Mutex/Condition/Event/Group replacements for the removed Thread.Mutex/RwLock/Condition/Semaphore/WaitGroup/Pool, pthread/futex fallbacks
- **[std.atomic](references/std-atomic.md)** - Lock-free atomic operations: Value wrapper, fetch-and-modify (add/sub/and/or/xor), compare-and-swap, atomic ordering semantics, spin loop hints, cache line sizing

### Patterns & Best Practices
- **[Hardware SIMD intrinsics](references/simd-intrinsics.md)** - Beyond `@Vector`: calling LLVM target intrinsics (`extern fn @"llvm.x86.avx2.pmadd.wd"` / `@"llvm.aarch64.neon.udot…"`) for ops with no `@Vector` form (udot, vpsadbw, vpmaddubsw); why this beats inline asm (optimizer-transparent vs opaque); perf gotchas (natural result layout, comptime mode params, manual unroll); cross-arch validation via Rosetta / static-musl + scp / asm-diff
- **[Data-Oriented Design](references/data-oriented-design.md)** - **Load when designing data structures for hot paths, large homogeneous collections, compilers/parsers, ECS, or any memory-footprint-bound code.** From Andrew Kelley's DoD talk applied to the Zig compiler: cache-line mental model (CPU fast, memory slow; compute over memoize), struct size/alignment/padding rules, and six shrink-the-struct techniques — indexes instead of pointers (with `enum(u32)` newtype handles), booleans out of band, struct-of-arrays via MultiArrayList, sparse data in hash maps, encodings instead of fat tagged unions, and constraining ranges/dropping derivable data. Includes the compiler case study (token 64→5 B, AST 120→15.6 B, ZIR 54→20.3 B; −22% then −39% wall-clock) and an anti-pattern checklist
- **[Quality Tooling](references/quality-tooling.md)** - Coverage (kcov, and why in-file tests wreck the denominator), dead-code detection (nothing finds unused *functions* — compiler laziness, zlint's `unused-decls` covers only constants), duplicate detection (jscpd + the `--max-lines` trap), zlint (⚠️ Homebrew's `zlint` is an X.509 linter), and the built-in fuzzer (`*Smith` signature, corpus economics, coverage plateaus)
- **[Zig Patterns](references/patterns.md)** - **Load when writing new code or reviewing code quality.** Comprehensive best practices extracted from the Zig standard library: quick patterns (memory/allocators, file I/O, HTTP, JSON, testing, build system) plus idiomatic code patterns covering syntax (closures, context pattern, options structs, destructuring), polymorphism (duck typing, generics, custom formatting, dynamic/static dispatch), safety (diagnostics, error payloads, defer/errdefer, compile-time assertions), and performance (const pointer passing)
- **[Production Patterns](references/production-patterns.md)** - **Load when building large-scale Zig systems or optimizing performance.** Real-world patterns from Bun, Ghostty, TigerBeetle: modular build systems, CPU feature locking, pre-allocated message pools, counting allocators, SIMD with scalar fallback, intrusive linked lists, cache-line aligned SoA, work-stealing thread pools, SmolStr (15-byte SSO), comptime string maps, EnumUnionType generation, VOPR fuzzing, snapshot testing, edge-biased fuzz generation, platform abstraction facades, Objective-C bridges, opaque C wrappers with RAII, packed struct bitfields, Result union types, radix sort, tournament trees
- **[MCP Server Patterns](references/mcp-server-patterns.md)** - **Load when building MCP servers, LSP bridges, JSON-RPC services, or protocol translators in Zig.** Patterns from zig-mcp: newline-delimited vs Content-Length transport, thread-based request correlation with ResetEvent, arena-per-request memory, child process lifecycle with pipe ownership transfer, tool registry with function pointers, std.json.Stringify for manual JSON building, lazy document sync with double-check locking, graceful degradation, auto-reconnect on crash, comptime schema generation, file URI encoding, common serialization gotchas
- **[Gotchas](references/zig-gotchas.md)** - **Load when debugging code that compiles but misbehaves, or before a release.** Traps found in production code, each with its 0.17 status (0.17.0-only ones marked fixed in 0.17.1): what 0.17 changed silently (@bitCast arrays, @hasDecl, containsAtLeastScalar, SafeAllocator RSS), tuple swap, generic struct identity, @intFromFloat range, a pointer into a by-value parameter, cancellation behind Io.Reader, a custom Io.Reader with only `stream` (one call per small read), fiber contextSwitch, fuzz corpus length prefix, self-hosted vs LLVM backend, allocRemaining limit, a struct holding a slice into its own field, byte-loop array/vector @bitCast, HashMap tombstones, byte-loop memcmp/secureZero, std.mem.find over secrets (Boyer-Moore-Horspool), ecdsa SecretKey.fromBytes without a range check, key schedules on the stack, build.zig.zon facts
- **[Code Review](references/code-review.md)** - **Load when reviewing Zig code.** Systematic checklist organized by confidence level: ALWAYS FLAG (removed features, changed syntax, API changes), FLAG WITH CONTEXT (exception safety bugs, missing flush, allocator issues), SUGGEST (style improvements). Includes migration examples for 0.14/0.15 breaking changes

### Serialization
- **[std.json](references/std-json.md)** - JSON parsing, serialization, dynamic values, streaming, custom parse/stringify
- **[std.zon](references/std-zon.md)** - ZON (Zig Object Notation) parsing and serialization for build.zig.zon, config files, data interchange

### Testing & Debug
- **[std.testing](references/std-testing.md)** - Unit test assertions and utilities
- **[std.debug](references/std-debug.md)** - Panic, assert, stack traces, hex dump, format specifiers
- **[std.log](references/std-log.md)** - Scoped logging with configurable levels and output

### Metaprogramming
- **[Comptime Reference](references/comptime.md)** - Comptime fundamentals, type reflection (`@typeInfo`, `@TypeOf`; types built with `@Int`/`@Struct`/`@Union`), loop variants (`comptime for` vs `inline for`), branch elimination, type generation, comptime limitations
- **[std.meta](references/std-meta.md)** - Type introspection, field iteration, stringToEnum, generic programming

### Compiler Utilities
- **[std.zig](references/std-zig.md)** - AST parsing, tokenization, source analysis, linters, formatters, ZON parsing

### Security & Cryptography
- **[std.crypto](references/std-crypto.md)** - Hashing (SHA2, SHA3, Blake3), AEAD (AES-GCM, ChaCha20-Poly1305), signatures (Ed25519, ECDSA), key exchange (X25519), password hashing (Argon2, scrypt, bcrypt), secure random, timing-safe operations

### Build System
- **[std.Build](references/std-build.md)** - Build system: build.zig, modules, dependencies, build.zig.zon, steps, options, testing, C/C++ integration

### Interoperability
- **[C Interop](references/c-interop.md)** - Exporting C-compatible APIs: `export fn`, C calling convention, building static/dynamic libraries, creating headers, macOS universal binaries, XCFramework for Swift/Xcode, module maps
