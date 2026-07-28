# gcam-hpc-PKU Wiki

<img src="images/gcam-hpc-tutorial-Run-title.png" alt="GCAM-HPC parallel scenario runs" width="1000">

This Wiki documents the PKU HPC workflow for
**BUILD → QUERY configuration → RUN → CSV merge**.

中文: [Home](Home) | [编译](1-Build) | [运行](2-Run) | [查询](3-Query)

## Reading order

1. [Build GCAM](1-Build-EN)
2. [Run GCAM](2-Run-EN)
3. [Configure and execute QUERY](3-Query-EN)

QUERY must be configured before RUN. `run-pipeline.sh` synchronizes one prepared
QUERY set into scratch, executes it after every scenario run, and then merges
all scenario CSV files automatically.

## Current layout

```text
gcam-hpc-PKU/
├── gcam-core/ or gcam-china-*/
├── gcam-hpc-tools/
│   ├── build-tools/
│   │   ├── environment.sh
│   │   ├── gcam-hpc-pku-libs.zip
│   │   └── libs/                    # created by local extraction
│   ├── configuration-sets/
│   ├── query-tools/
│   │   ├── batch_query_generator/
│   │   └── user_batch_queries/
│   ├── run-tools/
│   └── run-pipeline.sh
├── gcam-runjob-log/
└── gcam-scratch/
    ├── input/
    └── output/
```

The single environment entry point is
`gcam-hpc-tools/build-tools/environment.sh`. It detects a GCAM source directory
through `gcam-*/cvs/objects/build/linux` and loads
`build-tools/profiles/<cluster>.profile`.

Git keeps the empty `gcam-runjob-log/` and `gcam-scratch/{input,output}/`
directories only. Runtime products, local tests and generated
`user_batch_queries/queries-*.xml` files are not uploaded to GitHub.

## Acknowledgements

This repository builds on previous work by [Jay Fuhrman at the University of
Virginia](https://github.com/jayfuhrman/gcam-hpc-starterpack). We gratefully
acknowledge his original `gcam-hpc-starterpack` project.
