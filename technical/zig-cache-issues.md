# Zig Build Cache & CI Issues

> deep dive from 2026-05-06, iter 7
> context: pixi CI fix (hashFiles for cache key), investigating why Zig caches are inconsistent

## The Two-Cache Architecture

Zig has two cache directories that are interdependent:

- **Global cache:** `~/.cache/zig` — fetched dependencies live here
- **Local cache:** `.zig-cache` — build artifacts live here, stores references to global cache entries

Clearing one without the other causes dangling references and broken builds. This is the root of many issues.

## Relevant Issues (ranked by CI impact)

### 1. Dangling References — Global/Local Cache Desync
- **Issue:** [ziglang/zig#10158](https://github.com/ziglang/zig/issues/10158)
- **Status:** Open since Zig 0.9, still not fixed
- **Impact:** If global cache is cleared but local cache isn't, builds fail with cryptic errors
- **CI relevance:** HIGH — CI runners may clear caches independently

### 2. `--cache-dir` Broken for Dependencies
- **Issue:** [ziglang/zig#24257](https://github.com/ziglang/zig/issues/24257)
- **Status:** Open
- **Impact:** `--cache-dir` flag redirects local cache but dependencies still write to default `.zig-cache`
- **CI relevance:** HIGH — breaks any attempt to centralize cache paths

### 3. Global Cache Corruption
- **Issue:** [ziglang/zig#23409](https://github.com/ziglang/zig/issues/23409)
- **Status:** Open
- **Impact:** Zig sometimes writes a bad entry to global cache that poisons ALL subsequent builds, across all clones. Only fix: `rm -rf ~/.cache/zig`
- **CI relevance:** HIGH — cached global cache carries the poison across runs

### 4. False Positive Cache Hits
- **Issue:** [ziglang/zig#23290](https://github.com/ziglang/zig/issues/23290)
- **Status:** Open
- **Impact:** Cache doesn't detect changes in included files (assembly `.include` directives documented)
- **CI relevance:** MEDIUM — changed code might not trigger rebuild

### 5. Non-Deterministic Builds Across CPU Types
- **Issue:** [ziglang/zig#22663](https://github.com/ziglang/zig/issues/22663)
- **Status:** Open
- **Impact:** Cache directory path gets embedded in debug info, varies by CPU type
- **CI relevance:** MEDIUM — matrix jobs on different runners get different cache hashes

### 6. FileNotFound Races
- **Issues:** [ziglang/zig#25192](https://github.com/ziglang/zig/issues/25192), [ziglang/zig#21881](https://github.com/ziglang/zig/issues/21881), [ziglang/zig#18763](https://github.com/ziglang/zig/issues/18763)
- **Status:** Open
- **Impact:** Cache entries disappear between write and read. More common on macOS, after system upgrades, with concurrent builds
- **CI relevance:** MEDIUM — parallel jobs can trigger this

### 7. aarch64 Linux Unreliable Cache
- **Issue:** [ziglang/zig#25039](https://github.com/ziglang/zig/issues/25039)
- **Status:** Open
- **Impact:** Random rebuilds on aarch64 Linux even when nothing changed. Not reproduced on x86_64
- **CI relevance:** MEDIUM — affects ARM CI runners

### 8. FileBusy with `./` Prefixed Tar Paths
- **Issue:** [ziglang/zig#23152](https://github.com/ziglang/zig/issues/23152)
- **Status:** Open
- **Impact:** `zig fetch` fails if tarball paths are prefixed with `./`
- **CI relevance:** LOW — affects specific tarballs

### 9. Symlinks in Tarballs Break Windows
- **Issue:** [ziglang/zig#17652](https://github.com/ziglang/zig/issues/17652)
- **Status:** Open, proposal [#22350](https://github.com/ziglang/zig/issues/22350) for `symlink_behavior` field
- **Impact:** Packages with symlinks can't unpack on Windows (AccessDenied). Hash differs cross-platform
- **CI relevance:** MEDIUM — affects cross-platform CI matrices

### 10. Umask Affects Tar Extraction
- **Issue:** [ziglang/zig#21866](https://github.com/ziglang/zig/issues/21866)
- **Status:** Open
- **Impact:** Restrictive umask (077) strips executable bits from extracted files
- **CI relevance:** LOW — but could affect hash if permissions are included

## Tar Inconsistency (Deep Dive)

### The Problem Layers

1. **GitHub tarballs aren't deterministic** — same commit, different fetch times, different bytes (compression, ordering, metadata)
2. **Zig hashes extracted content, not tarball** — supposed to be stable, but affected by layers below
3. **Symlinks break cross-platform** — Linux fine, Windows fails, hash differs
4. **Path prefix `./` inconsistency** — same content, different tar structure, different behavior
5. **Umask affects permissions** — different runners, different extracted file modes
6. **GNU tar vs BSD tar** — Linux vs macOS extraction differs (ordering, hardlinks, permissions, symlinks)

### What 0.16.0 Changed

After fetching, Zig now:
1. Deletes files not listed in `build.zig.zon`
2. Recompresses into canonical `$GLOBAL_ZIG_CACHE/p/$HASH.tar.gz`

This fixes layer 1 (non-deterministic tarballs) but not layers 3-6.

### Why `hashFiles('build.zig.zon')` Works (and Doesn't)

It fingerprints the dependency *declaration*, not the extracted content. Sidesteps the tar problem entirely. But:
- Doesn't catch `build.zig` changes
- First run always passes (no cache to be stale)
- mlugg/setup-zig's own cache may still serve stale artifacts underneath

## CI Caching Strategy

### What setup-zig Does
- Caches `~/.cache/zig` (global cache) across runs
- Redirects local caches to global cache for optimal reuse
- Includes OS in cache key by default
- Supports `cache-key` for matrix variables
- Clears cache when size exceeds 2GB (`cache-size-limit`)

### What Actually Works
- `hashFiles('build.zig.zon')` as cache key (catches dependency changes)
- Consider also hashing `build.zig` (catches build logic changes)
- Periodically purge global cache (prevents corruption carryover)
- Don't share caches across CPU architectures
- Accept that sometimes you need `rm -rf .zig-cache ~/.cache/zig` and rebuild from scratch

### The pixi CI Fix Context
- Original issue: hardcoded cache key meant stale dependency hashes
- Fix: `hashFiles('build.zig.zon')` in setup-zig cache-key
- Reality: only works because first run has no cache. mlugg's cache may still be stale underneath. Workaround: use GitHub Actions cache directly instead of relying on mlugg's cache.

## Resources
- [Zig 0.16.0 Release Notes](https://ziglang.org/download/0.16.0/release-notes.html) — dependency management changes
- [mlugg/setup-zig](https://github.com/mlugg/setup-zig) — CI action with caching
- [Zig Package Manager 101](https://ziggit.dev/t/package-manager-101-what-am-i-doing-wrong/3455) — common pitfalls
