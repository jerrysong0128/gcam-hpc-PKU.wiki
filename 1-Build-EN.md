[Home-EN](Home-EN)  
Step-1: [Build](1-Build-EN) · Step-2: [Run](2-Run-EN) · Step-3: [Query](3-Query-EN)

中文: [编译](1-Build)

# 1. Build GCAM

## 1.1 Download and upload the source

GitHub access from HPC login nodes may be unreliable. Download the required
release through a local browser:

- [gcam-core releases](https://github.com/JGCRI/gcam-core/releases)
- [gcam-china releases](https://github.com/umd-cgs/gcam-china/releases)

Upload the archive to the `gcam-hpc-PKU/` root and extract it. The source
directory must contain:

```text
cvs/objects/build/linux
```

Names such as `gcam-core/`, `gcam-core-v8.2/`, `gcam-china-v8/` and
`gcam-china-dev/` are detected automatically. If the workspace contains more
than one matching source directory, set `GCAMDIR` explicitly before sourcing
the environment.

## 1.2 Extract the HPC dependencies

The dependency bundle requires two extraction steps:

```sh
cd gcam-hpc-tools/build-tools
unzip gcam-hpc-pku-libs.zip
unzip archive/libs.zip
```

The result must be:

```text
libs/
├── boost-lib/
├── eigen/
├── jars/
├── java_linux/
└── tbb-linux/
```

Verify it:

```sh
test -d libs/boost-lib &&
test -d libs/eigen &&
test -d libs/jars &&
test -d libs/java_linux &&
test -d libs/tbb-linux
```

## 1.3 Configure the unified environment

Edit:

```text
gcam-hpc-tools/build-tools/environment.sh
```

At minimum, confirm:

```sh
export GCAM_HPC_WORKSPACE=/absolute/path/to/gcam-hpc-PKU
export GCAM_HPC_CLUSTER=wm2   # wm1, wm2, or a custom profile
```

Load it:

```sh
source gcam-hpc-tools/build-tools/environment.sh
```

For another cluster, copy `build-tools/profiles/custom.profile` to
`<cluster>.profile` and define its modules, dependency paths and Slurm
template.

## 1.4 Build

```sh
cd "$GCAM_LIB"
make clean
make gcam -j 16
```

`GCAM_LIB` points to `cvs/objects/build/linux` under the detected source.
Adjust the parallel job count to the cluster CPU allocation.

## 1.5 Checks

- The build command exits with status 0.
- The executable exists under the source tree at `exe/gcam.exe`.
- `GCAMDIR`, `GCAM_LIB` and `TOOLDIR` point to the intended directories.
- For missing Boost, Eigen, TBB, Java or JAR errors, check
  `build-tools/libs/` first and then the selected cluster profile.
