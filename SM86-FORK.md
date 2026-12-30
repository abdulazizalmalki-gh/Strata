# sm86-only fork

This branch (`sm86-only`) of [abdulazizalmalki-gh/Strata](https://github.com/abdulazizalmalki-gh/Strata)
slices upstream [Niko1221/Strata](https://github.com/Niko1221/Strata) (v0.2.46, engine 0.1.98,
base commit `60ae5d1`) down to **NVIDIA sm_86 only** (RTX 30 series).

## What changed

- `engine/cmake/backends/cuda.cmake` (`strata_cuda_toolchain`):
  the default `CMAKE_CUDA_ARCHITECTURES` is now `86`, and a guard refuses
  configure-time any list that is not exactly sm_86 — including
  `-DCMAKE_CUDA_ARCHITECTURES=120`, `native`, `all`, or a stray `CUDAARCHS`.
  `86-real` / `86-virtual` (PTX) spellings are accepted.
- `engine/CMakePresets.json`: the `cuda-compile` preset pins
  `86-real;86-virtual` (was `86-real;89-real;89-virtual`).
- `tools/docker/Dockerfile.src`: default `CUDA_ARCHITECTURES` is now `86`.
- Standalone family engines (`dsv41`, `glimmer`, `nemochonk`, `inkling2`)
  default to `86` when built on their own; the in-tree build inherits the
  root guard. Per-family packaging scripts under `tools/packaging/*/` still
  pass their upstream arch lists and will be refused by the guard — use the
  root build / preset / Dockerfile for sm_86 packages.
- HIP / Metal / SYCL sources are untouched and still in the tree; this fork
  simply never selects them (the CUDA guard only applies to CUDA builds).

## Build (sm_86)

```sh
cmake --preset cuda-compile        # from engine/  (Release, tests off, 86-real;86-virtual)
cmake --build --preset cuda-compile
```

or with Docker:

```sh
docker build -t strata:src-sm86 --build-arg STRATA_COMMIT=$(git rev-parse HEAD) \
  -f tools/docker/Dockerfile.src .
```

Needs CUDA >= 12.8 for the current upstream sources (12.0 on the build host
used for verification is too old; the sm_120a-gated code is skipped at
`86`, but `CMAKE_CUDA_COMPILER_VERSION >= 12.8` checks elsewhere still
configure fine — the compile itself needs a supported toolkit).

## Negative check

```sh
cmake -S engine -B /tmp/bad -DSTRATA_ENABLE_CUDA=ON -DCMAKE_CUDA_ARCHITECTURES=120
# -> FATAL_ERROR: Strata sm86-only fork: ... builds for NVIDIA sm_86 (RTX 30) only
```
