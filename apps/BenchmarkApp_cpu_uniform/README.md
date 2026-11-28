# BenchmarkApp_cpu_uniform

Throughput benchmark of the uniform-grid CPU app, one executable per code generation variant. It was added for
RISC-V vector (RVV) measurements (docs/notes8 of the walberla-rvv-support project), but the variants work on any CPU.

## How it was made

`main.cpp` and `LBMGeneration.py` were produced by the AppGenerator (`../AppGenerator/generate_app.py`, CPU,
uniform grid) with these user settings instead of the defaults, so that the time loop holds the flow solver only:

```python
turbine_output: bool = False
vtk_output: bool = False
field_map: set[Fields] = set()     # only the fields every app has: PDF, density, velocity, force, flag
with_snapshot: bool = False
generate_control: bool = False
```

Then:

- `LBMGeneration.py`: the streaming pattern and the instruction set come from the variant (see below); for in-place
  patterns the macroscopic getter is generated as `waLBerlaWind_MacroGetter_EVEN`/`_ODD`, as the AppGenerator does it.
- `main.cpp`: prints a checksum after the run (sum of the density and of |u|² over all interior cells), to compare
  variants; runs `Parameters.warmupSteps` (default 0) untimed steps before the timed ones; writes VTK files only
  if the configuration has an `Output.VTK` block (`benchmark.prm` has none, so timed runs are unchanged), e.g.
  `-Output.VTK.writeFrequency=20 -Output.VTK.fields.velocity=1` on the command line.
- `CMakeLists.txt`: one executable per variant.
- `benchmark.prm`: the generated `input.prm` with one 64³ block per process, 100 time steps and no turbine. The
  generated `input.prm` and the turbine data files (blade, tower, airfoils, controllers) are left out: without a
  turbine the app reads only `benchmark.prm` and `windDirectionChange.wd`.

## Variants

`WIND_BENCHMARK_VARIANTS` (CMake cache, default `pull_none;aa_none`) lists `<streaming pattern>_<instruction set>`:

- streaming pattern: `pull`, or an in-place pattern of lbmpy such as `aa`;
- instruction set: `none` (no explicit vectors; the compiler may still auto-vectorize) or any pystencils vector
  instruction set, e.g. `avx`, `rvv`, `rvv.our1-vf-fma-pf128`. With the pystencils branch of walberla-rvv-support,
  `<isa>.lgcy` names pystencils' own instruction set explicitly (`rvv.lgcy` is `rvv`) and `<isa>.our<N>` is an
  experimental backend of that project (`rvv.our1`, with options after `-`; `rvv.our2-vls<N>`, whose fixed-size
  vector types need `-mrvv-vector-bits=zvl`: `CMakeLists.txt` gives it to that variant's generated code only).

```bash
cmake ... -DWIND_BENCHMARK_VARIANTS="pull_none;aa_none;pull_rvv.lgcy;aa_rvv.our1-vf-fma"
make TurbineBenchmark_cpu_uniform_aa_rvv.our1-vf-fma
mpirun -np 1 ./TurbineBenchmark_cpu_uniform_aa_rvv.our1-vf-fma benchmark.prm
mpirun -np 8 ./TurbineBenchmark_cpu_uniform_aa_rvv.our1-vf-fma benchmark.prm -DomainSetup.domainSize="<128,128,128>"
```

Shifted-periodic inflow refuses in-place patterns (`main.cpp`), so `benchmark.prm` uses periodic inflow and outflow.
