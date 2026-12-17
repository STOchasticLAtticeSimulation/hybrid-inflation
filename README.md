# hybrid-inflation

Code and data used in

> T. Murata and Y. Tada, "STOchastic LAttice Simulation of hybrid inflation",
> [arXiv:2603.04850](https://arxiv.org/abs/2603.04850).

This repository is a snapshot of the STOLAS (STOchastic LAttice Simulation) code for hybrid inflation
as used in the paper above.

## Note on versions

The hybrid inflation model (`MODEL=3`) of the main STOLAS code
([STOLAS_dist](https://github.com/STOchasticLAtticeSimulation/STOLAS_dist), *STOLAS/* directory)
is under continued development, so its specification (parameters, output files, file naming, etc.)
may differ from that of the code here. The two are not guaranteed to share the same interface or to
give identical results. This repository is kept as it was used for the paper.

## Contents

- `STOLAS.cpp`, `STOLAS.hpp`: main simulation
- `noisemap.cpp`: pre-generation of the noise maps (split into `totalnoiseNo` chunks)
- `model.hpp`: model and its parameters (`NFIELDS`, potential, initial values, ...)
- `parameters.hpp`: simulation parameters (box size, step width, outputs, directories, ...)
- `src/`: helper headers (FFT, noise generation, output, zoom-in, ...)
- `Hybrid.sh`, `bnoisemap.sh`: job scripts (SGE style) for the simulation and the noise-map generation
- `Fig4_sample/`: sample animations

## Build

Requirements: a C++14 compiler with OpenMP, FFTW3 (with threads), and Boost.
The `Makefile` assumes macOS with Homebrew (`libomp`, `boost` under `/opt/homebrew`);
edit `CPPFLAGS` / `LDFLAGS` for other environments.

```sh
make
```

This builds `noisemap` and `STOLAS`.

## Run

1. Generate the noise maps for each index `i` (stored in `noisedata/noiselist_i/`):
   ```sh
   mkdir -p noisedata/noiselist_0
   ./noisemap 0
   ```
2. Run the simulation with the same index:
   ```sh
   mkdir -p data/<model>/animation   # <model> is the model name in model.hpp
   ./STOLAS 0
   ```

`Hybrid.sh` and `bnoisemap.sh` do these steps in a loop over indices.
Output goes to the directory set by `sdatadir` in `parameters.hpp` (default `data`).
