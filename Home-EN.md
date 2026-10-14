# gcam-hpc-PKU Wiki

<img src="images/gcam-hpc-tutorial-Run-title.png" alt="GCAM-HPC parallel scenario runs" width="1000">

This Wiki documents the PKU HPC workflow for
**BUILD → RUN → QUERY**.

中文: [Home](Home) | [编译](1-Build) | [运行](2-Run) | [查询](3-Query)

## BUILD

[Prepare the GCAM environment and compile the model](1-Build-EN).

## RUN

[Configure a scenario batch, submit Slurm jobs and monitor status](2-Run-EN).

## QUERY

Choose how to extract output:

- [Option 1: GCAM QUERY (default)](3-Query-EN#option-1-gcam-query-default): select queries and export query CSVs.
- [Option 2: gcamreport](gcamreport-EN): prepare the reporting SIF and export IAMC CSVs.

See the [QUERY page](3-Query-EN) for the arguments and output filenames.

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
│   │   ├── gcamreport/            # Git submodule
│   │   ├── gcamchina-report/      # Git submodule
│   │   ├── reporting/            # HPC adapters and reporting guides
│   │   └── user_batch_queries/
│   ├── run-tools/
│   └── run-pipeline.sh
├── gcam-runjob-log/
└── gcam-scratch/
    ├── input/
    └── output/
```

Git keeps the empty `gcam-runjob-log/` and `gcam-scratch/{input,output}/`
directories only. Runtime products, local tests and generated
`user_batch_queries/queries-*.xml` files are not uploaded to GitHub.

## Acknowledgements

This repository builds on previous work by [Jay Fuhrman at the University of
Virginia](https://github.com/jayfuhrman/gcam-hpc-starterpack). We gratefully
acknowledge his original `gcam-hpc-starterpack` project.
