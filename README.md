# Decypharr, patched

Upstream [sirrobot01/decypharr](https://github.com/sirrobot01/decypharr) plus fixes that aren't merged yet:

| Patch | Fixes |
|---|---|
| `patches/0001-fuse-skip-invalid-dirent-names.patch` | One name the kernel rejects (empty, `.`/`..`, `/`, NUL, over 1024 bytes) fails a whole FUSE readdir with `Input/output error`. Skip such names with a rate-limited warning. |
| `patches/0002-nntp-log-panic-value-and-stack.patch` | Recovered NNTP panics log as `panic={}`. Log the text, type and (rate-limited) stack. |
| `patches/deps/0001-rapidyenc-uu-zero-length.patch` | rapidyenc `detectFormat` panics with `slice bounds out of range [1:0]` on a body line starting with `` ` `` or a space, so that segment fails on every provider. |

Upstream fixed #474, #475 and #488 on its `beta` branch (67140cc, 1051ffd, cb8e790), so those patches were dropped. These three are rebased on beta bf1d4f4 and also built and tested there.

To build beta: **Actions → Build patched Decypharr → Run workflow** with `tag: beta` and `force` ticked. That pushes `:beta-patched` (and `:latest`).

## How it works

`.github/workflows/build-patched.yml` runs daily:

1. Finds upstream's latest stable tag (no beta/rc).
2. Stops if `ghcr.io/beisem/decypharr:<tag>-patched` already exists.
3. Clones that tag and applies each patch. A patch upstream already merged is skipped. A patch that no longer applies **fails the run**, and GitHub emails you.
4. Runs `go build ./...` and the tests for the patched packages.
5. Builds the image with upstream's Dockerfile and pushes `:<tag>-patched` and `:latest`.

Run it by hand from **Actions → Build patched Decypharr → Run workflow**. Fill in `tag` to build a specific upstream tag, and tick `force` to rebuild one that already exists.

## When upstream fixes something

When the log says a patch "is already in upstream", delete that file from `patches/`. When both are gone, switch back to the upstream image (`cy01/blackhole`).
