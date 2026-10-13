# gcam-hpc-PKU Wiki

<img src="images/gcam-hpc-tutorial-Run-title.png" alt="GCAM-HPC parallel scenario runs" width="1000">

This Wiki documents the PKU HPC workflow for
**BUILD → reporting configuration → RUN → CSV merge**.

中文: [Home](Home) | [编译](1-Build) | [运行](2-Run) | [查询](3-Query)

## Reading order

1. [Build GCAM](1-Build-EN).
2. Configure [native QUERY](3-Query-EN) or [gcamreport → IAMC](gcamreport-EN).
3. [Submit the run](2-Run-EN); the IAMC page includes its full submission commands.

## Select CSV output

| Entry | Models | Configuration and result |
| --- | --- | --- |
| [Native QUERY](3-Query-EN) | gcam-core / gcam-china | Default; QUERY XML, merged `Final_<jobid>.csv` |
| [gcamreport → IAMC](gcamreport-EN) | gcam-core / gcam-china | Shared SIF and `report-config.R`, merged `IAMC_Final_<jobid>.csv` |

The [dedicated IAMC page](gcamreport-EN) covers environment configuration,
container preparation and submission. With `--postprocess gcamreport`, China
uses its reporting submodule's R code automatically; core uses the gcamreport
package. Both export IAMC CSVs for shell merging without preparing native
QUERY XML. The current China CSV contains national results.

Clone with `--recurse-submodules`; after updates, run
`git submodule update --init --recursive` at the repository root to populate
both reporting source directories.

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
