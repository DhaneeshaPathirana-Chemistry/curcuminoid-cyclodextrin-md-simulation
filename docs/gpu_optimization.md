# GPU Acceleration and Performance Optimization of GROMACS

## Overview

Developing a GPU-accelerated molecular dynamics (MD) workflow in Google Colab. The objective was to overcome the computational limitations of CPU-only simulations and make longer production trajectories practical using available cloud resources.

The workflow progressed from a CPU-only GROMACS installation through unsuccessful CUDA build attempts, successful compilation from source, and iterative adjustment of CPU–GPU task allocation. The final configuration completed 100 ns production runs in approximately two hours on an NVIDIA A100 GPU.

**Key result:** the two archived 100 ns production logs report **1,261.340 and 1,283.527 ns/day**, respectively, for a 4,298-atom system.

## 1. Initial computational limitations

The initial Google Colab workflow used a CPU-only GROMACS 2021.4 installation. Early saved outputs reported throughputs of 10.233 and 11.701 ns/day. Switching to an A100 runtime improved CPU-side throughput to approximately 32 ns/day, but the installed GROMACS executable could not use the GPU.

Requesting GPU offloading with `-nb gpu` resulted in an error indicating that the binary had been built without GPU support. The presence of a compatible GPU alone was therefore insufficient; the executable also required CUDA support.

Diagnostic commands:

```bash
nvidia-smi
which gmx
gmx --version
```

The important distinction was between GPU availability at the hardware level and GPU support in the GROMACS build.

## 2. CUDA-enabled compilation

### 2.1 Unsuccessful build attempts

The first attempt to compile GROMACS 2024.3 used the following CMake options:

```bash
cmake .. -DGMX_GPU=ON -DGMX_MPI=OFF
```

CMake rejected `ON` as an invalid value for `GMX_GPU`. The option was subsequently changed to `CUDA`:

```bash
cmake .. -DGMX_GPU=CUDA -DGMX_MPI=OFF
```

This attempt encountered a second configuration error: the required single-precision FFTW library (`libfftw3f`) could not be located. The CMake output suggested allowing GROMACS to build FFTW internally.

### 2.2 Successful GROMACS 2023.3 build

I subsequently compiled GROMACS 2023.3 with CUDA support and the GROMACS-managed FFTW build. The following shell commands reproduce the core build sequence recorded in my notebook, assuming a compatible CUDA toolkit, C/C++ compiler, CMake and build tools are already installed:

```bash
wget https://ftp.gromacs.org/pub/gromacs/gromacs-2023.3.tar.gz
tar -xzf gromacs-2023.3.tar.gz
cd gromacs-2023.3
mkdir -p build
cd build
cmake .. \
    -DGMX_GPU=CUDA \
    -DCMAKE_INSTALL_PREFIX=/usr/local/gromacs \
    -DGMX_BUILD_OWN_FFTW=ON
make -j4
make install
source /usr/local/gromacs/bin/GMXRC
gmx --version
```

The original notebook also attempted installation of CUDA toolkit packages through `apt-get` and configured `PATH` and `LD_LIBRARY_PATH` in Python. The production logs independently confirm that the executable ultimately used was CUDA-enabled GROMACS 2023.3, compiled with CUDA 12.8.93. The package installation commands are not presented as a universal Colab setup because runtime images and available CUDA packages can change.

## 3. Iterative execution configuration

### 3.1 Initial GPU execution

An early completed 5 ns GPU run was launched using:

```bash
gmx mdrun -deffnm step5_production -v -ntomp 4 -gpu_id 0
```

The saved output reported 1,078.723 ns/day. GPU task selection was left to GROMACS defaults in this command.

### 3.2 Explicit bonded interaction offloading

I tested a configuration requesting additional GPU offloading:

```bash
gmx mdrun -deffnm step5_production -v \
    -nb gpu -pme gpu -bonded gpu -update gpu -ntomp 2
```

This failed because none of the bonded interaction types in the system were implemented for the requested GPU bonded calculation. I removed the explicit `-bonded gpu` option rather than modifying the molecular topology to accommodate the hardware.

### 3.3 Final production configuration

```bash
gmx mdrun -deffnm step5_production -v \
    -nb gpu -pme gpu -update gpu -ntomp 2
```

A subsequent 5 ns run reported 1,143.283 ns/day. The same command was used for the archived 100 ns production runs.

| Option | Purpose |
| --- | --- |
| `-nb gpu` | Offload short-range nonbonded calculations |
| `-pme gpu` | Offload particle mesh Ewald electrostatics |
| `-update gpu` | Perform coordinate updates and constraints on the GPU |
| `-ntomp 2` | Request two OpenMP threads per rank |
| `-v` | Display progress information |

The production logs confirm one thread-MPI rank, two OpenMP threads, and both PP and PME tasks mapped to GPU 0. These settings were effective for this system; they are not claimed to be universally optimal.

## 4. Recorded performance

The following values are transcribed from saved notebook outputs and original production logs, rather than estimated from hardware specifications.

| Execution configuration | Recorded duration | Throughput (ns/day) | Source |
| --- | ---: | ---: | --- |
| Early CPU-only run | 1 ns | 10.233 | N1 |
| Early CPU-only run | 1 ns | 11.701 | N2 |
| CPU-only execution on A100 runtime | 5 ns requested | 32.121 | N3 |
| CPU-only execution on A100 runtime | 5 ns | 32.129 | N3 |
| CUDA, four OpenMP threads | 5 ns | 1,078.723 | N4 |
| CUDA, two OpenMP threads, explicit offloading | 5 ns | 1,143.283 | N4 |
| CUDA, short test with 4 fs timestep | 1 ns | 1,796.305 | N4 |
| CUDA, production notebook | 100 ns | 1,138.379 | N4 |
| CUDA, production log, 31 August 2026 | 100 ns | 1,283.527 | L1 |
| CUDA, production log, 1 September 2026 | 100 ns | 1,261.340 | L2 |

The 32.121 ns/day output has a reported wall time inconsistent with a complete 5 ns run at that throughput; it is retained as a recorded output, not used as a completed-run timing benchmark. The 32.129 ns/day run is the more useful CPU reference.

The short 1 ns test used 250,000 steps, implying a 4 fs timestep, whereas the archived production runs used 2 fs. Its throughput is therefore not directly comparable to the 100 ns results and does not establish the suitability of a 4 fs timestep for this system.

The ratio between the best archived production throughput and the 32.129 ns/day CPU reference is approximately 39.95. This is an **observed throughput ratio, not a controlled hardware speedup**, because system size, software version and execution settings were not held constant. The separate effects of thread count and GPU offloading were also not isolated.

## 5. Verified 100 ns production configuration

| Parameter | Recorded configuration |
| --- | --- |
| GROMACS | 2023.3, mixed precision |
| GPU | NVIDIA A100-SXM4-40GB |
| GPU compute capability | 8.0 |
| CUDA compiler | 12.8.93 |
| CUDA driver / runtime | 13.0 / 12.8 |
| CPU | Intel Xeon @ 2.20 GHz |
| Available CPU cores / logical processors | 6 / 12 |
| MPI ranks / OpenMP threads per rank | 1 / 2 |
| CPU SIMD | AVX-512 |
| GPU FFT library | cuFFT |
| System size | 4,298 atoms |
| Integration timestep | 2 fs |
| Production steps | 50,000,000 |
| Production duration | 100 ns |
| Target temperature / pressure | 298 K / 1 bar |
| Compressed trajectory interval | 100 ps |

### Archived production results

| Completion date | Wall time | Throughput (ns/day) |
| --- | ---: | ---: |
| 31 August 2026 | 6,731.454 s (1 h 52 min 11 s) | 1,283.527 |
| 1 September 2026 | 6,849.859 s (1 h 54 min 9 s) | 1,261.340 |

The arithmetic mean of these two recorded throughputs is 1,272.434 ns/day. The mean wall time is approximately 1 h 53 min 11 s. These are separate completed executions; they are not asserted to be statistically independent scientific replicates.

## 6. Runtime profiling and remaining optimization opportunities

The original GROMACS timing reports provide the following breakdown:

| Activity | 31 August (%) | 1 September (%) |
| --- | ---: | ---: |
| Launch PP GPU operations | 31.0 | 31.0 |
| PME GPU mesh | 27.3 | 27.5 |
| Force calculations | 21.3 | 21.1 |
| Neighbor search | 13.5 | 13.4 |
| Wait GPU state copy | 2.4 | 2.5 |
| Nonbonded X/F buffer operations | 0.1 | 0.1 |
| Rest | 4.4 | 4.4 |

Percentages are rounded by GROMACS; these categories are not measurements of GPU utilization. Trajectory writing accounted for less than one second in each timing report.

GROMACS automatically adjusted `nstlist` from 20 to 100 and `rlist` from 1.221 to 1.338 nm in the archived configuration. The logs also suggested testing CPU thread pinning (`-pin on`) and a longer neighbor-list update interval. These are potential future tests, not completed optimization steps.

## 7. Reproducibility and scientific validation

To reproduce the execution workflow, prepare a validated production `.tpr` file, confirm the CUDA-enabled executable and compatible GPU, execute the final command, and retain the resulting `.log`, `.edr`, `.xtc`, `.gro` and checkpoint files. Check the final integration step and the `Finished mdrun` and `Performance:` entries in the log. Wall times above exclude compilation, input preparation and cloud storage transfers.

For future controlled benchmarking, use the same `.tpr`, timestep, output intervals and GROMACS build for CPU and GPU runs, vary one execution parameter at a time, and repeat measurements. Record hardware, wall time and throughput for every run.

Computational completion does not establish physical equilibration or trajectory validity. In particular, the 31 August log reports an initial pressure-scaling warning and a starting temperature of approximately 67 K before approaching the 298 K target. The equilibration and production starting state should be reviewed separately before interpreting that trajectory scientifically.

## 8. Evidence and provenance

Source identifiers refer to original saved files used to reconstruct the workflow. Notebook cell indices below are zero-based. Files are listed for traceability; this document does not assume that they have already been uploaded to the repository.

| ID | Original file | Relevant evidence |
| --- | --- | --- |
| N1 | `bCD_Curcumin_Colab.ipynb` | Cell 9: CPU performance |
| N2 | `bCD_cur_MD_30ns.ipynb` | Cell 5: actual 1 ns output despite filename |
| N3 | `bCD_curcumin_MD_5ns_A100.ipynb` | Cells 7–10, 12: GPU error, CPU outputs and failed builds |
| N4 | `bCD_Cur_MD_5ns_A100_GPU.ipynb` | Cells 15, 22–23, 34–35, 39, 43: build, execution and performance |
| L1 | `step5_production(1).log` | 31 August production hardware, parameters and timing |
| L2 | `step5_production.log` | 1 September production hardware, parameters and timing |

## References

- Abraham, M. J. et al. (2015). GROMACS: High performance molecular simulations through multi-level parallelism from laptops to supercomputers. *SoftwareX*, 1–2, 19–25.
- GROMACS 2023.3 software release: https://doi.org/10.5281/zenodo.10017686

