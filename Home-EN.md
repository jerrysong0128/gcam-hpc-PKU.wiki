# gcam-hpc-PKU Wiki

This wiki records the working workflow for this repository. The goal is straightforward: clone `gcam-hpc-PKU`, then build GCAM, submit runs on PKU HPC, and collect the outputs.

This guide follows the GCAM workflow used on PKU HPC.

中文: [Home](Home) | [编译](1-Build) | [运行](2-Run) | [查询](3-Query)

## Before You Start

- `GCAM_WORKSPACE` is used during build time and should point to the repository root.
- `GCAM_HPC_WORKSPACE` is used during run time and should point to the same repository root.

## Main Directories

- `gcam-core`: GCAM core source and build output.
- `gcam-hpc-tools/build-tools`: build setup files, dependency archives, and third-party libraries.
- `gcam-hpc-tools/run-tools`: scripts for submission, permutation generation, and query collection.
- `gcam-hpc-tools/configuration-sets`: default configuration files and batch XML examples.
- `gcam-hpc-tools/query-tools`: query generator and user query XML files.
- `gcam-scratch`: scratch space created at runtime for temporary files and outputs.

## Reading Order

Step-1: [How to build GCAM on HPC](1-Build-EN)  
Step-2: [How to run GCAM on HPC](2-Run-EN)  
Step-3: [How to query GCAM output on HPC](3-Query-EN)

## Check These Paths First

This wiki follows the scripts in the repository as they are.
If you move the project to another machine, cluster, or directory layout, check these paths first and update them to match your environment:

- `gcam-hpc-tools/gcam_workspace.setup`
- `gcam-hpc-tools/build-tools/gcam-hpc-build-relative-libs-wm2.setup`
- `gcam-hpc-tools/build-tools/gcam-hpc-build-shared-libs-wm1.setup`
- `gcam-hpc-tools/master.sh`
- `gcam-hpc-tools/run-tools/run-template/gcam_template_WM1.slurm`
- `gcam-hpc-tools/run-tools/run-template/gcam_template_WM2.slurm`
