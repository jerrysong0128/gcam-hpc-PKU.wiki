[Home-EN](Home-EN)  
Step-1: [How to build GCAM on HPC](1-Build-EN)  
Step-2: [How to run GCAM on HPC](2-Run-EN)  
Step-3: [How to query GCAM output on HPC](3-Query-EN)

中文: [Home](Home) | [编译](1-Build) | [运行](2-Run) | [查询](3-Query)

This page explains how to build `gcam-hpc-PKU` until it produces `gcam-core/exe/gcam.exe`.

# 1. Build GCAM

## 1.1 Initialize the repository

Clone the repository and fetch its submodules.

```sh
git clone https://github.com/jerrysong0128/gcam-hpc-PKU.git
cd gcam-hpc-PKU
git submodule update --init --recursive
```

If `gcam-core` still misses `hector` or `modelinterface`, pull them in explicitly:

```sh
cd gcam-core
make install_hector
git submodule update --init cvs/objects/climate/source/hector
git submodule update --init output/modelinterface/modelinterface
```

## 1.2 Choose a build setup

The repository provides two build setups.

- WM1 uses shared dependencies through `gcam-hpc-tools/build-tools/gcam-hpc-build-shared-libs-wm1.setup`
- WM2 uses local dependencies through `gcam-hpc-tools/build-tools/gcam-hpc-build-relative-libs-wm2.setup`

Do not mix the two. Their paths, modules, and partition settings are different.

The dependency artifacts visible in the repository are mainly:

- `gcam-hpc-tools/build-tools/archive/jars.zip`
- `gcam-hpc-tools/build-tools/lib/eigen-3.4.0`

If the paths in the setup file do not match your local tree, update them to match your actual installation.

## 1.3 Set environment variables

Set the workspace root first, then source the setup file for the build mode you want.

WM2 example:

```sh
export GCAM_WORKSPACE=/path/to/gcam-hpc-PKU
source gcam-hpc-tools/build-tools/gcam-hpc-build-relative-libs-wm2.setup
```

WM1 example:

```sh
export GCAM_HPC_PKU_HOME=/path/to/gcam-hpc-PKU
source gcam-hpc-tools/build-tools/gcam-hpc-build-shared-libs-wm1.setup
```

If you use the WM1 scripts from this repository, replace the `GCAM_HPC_PKU_HOME` placeholder in `gcam-hpc-build-shared-libs-wm1.setup` with your absolute path.

## 1.4 Build

Go into `gcam-core`, clean the previous build, then compile.

```sh
cd gcam-core
make clean
make gcam -j 8
```

`-j 8` means eight parallel jobs. Adjust it to your CPU quota if needed.

## 1.5 Success criteria

These signs usually mean the build finished successfully:

- `gcam-core/exe/gcam.exe` exists
- `make` prints `BUILD COMPLETED`
- `cvs/objects/build/linux` does not show new errors

## 1.6 Common issues

- `GCAM_WORKSPACE` is not set correctly, so the setup file cannot find the source tree or libraries.
- Paths in `build-tools` do not match the setup file, especially `jars`, `eigen`, `java_linux`, `tbb-linux`, and `boost-lib`.
- Submodules were not fetched, so `hector` or `modelinterface` is missing.
- WM1 and WM2 setups were mixed, which breaks module, partition, or dependency paths.
