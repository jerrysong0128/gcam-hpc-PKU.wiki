# gcam-hpc-PKU Wiki

<img src="images/gcam-hpc-tutorial-Run-title.png" alt="GCAM-HPC parallel scenario runs" width="1000">

This Wiki documents the PKU HPC workflow for
**BUILD → RUN → QUERY**. QUERY offers the default GCAM QUERY option
and gcamreport.

中文: [Home](Home) | [编译](1-Build) | [运行](2-Run) | [查询](3-Query)

## BUILD

Follow the [build guide](1-Build-EN) to prepare the environment and compile GCAM.
Clone with `--recurse-submodules`; after updates, run
`git submodule update --init --recursive` at the repository root to populate
both reporting source directories.

## RUN

Follow the [run guide](2-Run-EN) to submit a scenario batch. Configure your
chosen QUERY option below before submission; the pipeline queries each
scenario after the model runs and merges the CSVs.

## QUERY

Use the [QUERY guide](3-Query-EN) to choose the output:

| Option | Models | Configuration and result |
| --- | --- | --- |
| [Option 1: GCAM QUERY (default)](3-Query-EN#option-1-gcam-query-default) | gcam-core / gcam-china | QUERY XML, merged `Final_<jobid>.csv` |
| [Option 2: gcamreport](3-Query-EN#option-2-gcamreport) | gcam-core / gcam-china | Shared SIF and `report-config.R`, merged `IAMC_Final_<jobid>.csv` |

gcamreport is Option 2 within QUERY. Its [dedicated page](gcamreport-EN)
covers environment configuration, container preparation and submission.
With `--postprocess gcamreport`, China uses its reporting submodule's R code
automatically; core uses the gcamreport package. Both export IAMC CSVs for
shell merging without preparing native QUERY XML. The current China CSV
contains national results.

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
