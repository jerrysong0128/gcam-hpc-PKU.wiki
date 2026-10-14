[Home](Home-EN) → [3. QUERY](3-Query-EN) → Option 2: gcamreport · [中文](gcamreport)

# gcamreport: export IAMC CSV

This page covers the SIF, report configuration and IAMC output for QUERY
Option 2. See [BUILD](1-Build-EN) for the model and unified environment,
and [RUN](2-Run-EN) for submission and job management.

## 1. Prepare or reuse the SIF

The default file is `containers/gcamreport/gcamreport.sif`. Reuse it when
available. gcam-core and GCAM-China share this SIF, which supplies R, Java
and reporting dependencies; no host R installation is needed.

### First build

Use a **Linux x86_64** machine where container builds are allowed and the
image registry and CRAN are reachable. It needs rsync, Apptainer/Singularity,
and the default downloader's curl, jq, sha256sum, stat and tar. Native
macOS/ARM cannot run the preparation script.

```bash
cd /absolute/path/to/gcam-hpc-PKU
git submodule update --init --recursive
export GCAMREPORT_MODULE=singularity/3.11.3  # PKU wm2; use your site's module
bash gcam-hpc-tools/query-tools/reporting/prepare-container.sh
```

The script selects usable Docker or a sandbox, installs and validates the
dependencies, then publishes the SIF. Building requires network access;
subsequent compute jobs use the image offline. If built elsewhere, transfer
the file to its default HPC location and ensure compute nodes can read it.

### Select another SIF or rebuild

A custom path must be absolute and readable on the compute nodes. Set it
before submission:

```bash
export GCAMREPORT_SIF=/absolute/path/to/gcamreport.sif
```

The script does not overwrite an existing SIF. To rebuild, choose another
output directory:

```bash
bash gcam-hpc-tools/query-tools/reporting/prepare-container.sh \
    /absolute/path/to/new-container-directory
export GCAMREPORT_SIF=/absolute/path/to/new-container-directory/gcamreport.sif
```

HPC execution loads `singularity/3.11.3` by default, controlled by
`GCAMREPORT_MODULE`. Use your site's module, or set
`export GCAMREPORT_MODULE=""` when the runtime is already on PATH.
For image sources, caches and optional build parameters, see the
[reporting README's SIF section](https://github.com/jerrysong0128/gcam-hpc-PKU/blob/main/gcam-hpc-tools/query-tools/reporting/README.md#2-prepare-or-reuse-the-reporting-container).

## 2. Configure the report

Edit `gcam-hpc-tools/query-tools/reporting/report-config.R`. The defaults are:

```r
report_options <- list(
  final_year = 2100,
  desired_regions = "All",
  excluded_regions = character(),
  desired_variables = "All",
  inverse_desired_variables = FALSE,
  ignore = c("scrap-constraint", "CO2_NearTerm", "globalCO2_LTG"),
  save_output = FALSE,
  launch_ui = FALSE,
  interactive = FALSE
)
```

Use `desired_variables = c("Population", "Emissions|CO2")` for specific
variables, or `c("Emissions|CO2*")` for a variable family. Setting
`inverse_desired_variables = TRUE` excludes the listed variables.
`final_year` sets the last output year.

For core, `desired_regions` and `excluded_regions` select regions; the
selection also affects the World aggregate. China currently exports national
`China` results, with variable and year filtering. See
[GCAM-China reporting notes](gcamchina-report) for regional scope and source details.

Keep `save_output`, `launch_ui` and `interactive` at `FALSE` for batch runs.
Report configuration changes require no SIF rebuild. For a separate config,
copy the R file and set this before submission:

```bash
export GCAMREPORT_CONFIG=/absolute/path/to/my-report-config.R
```

Use one consistent configuration per batch and keep it unchanged while jobs run.

## 3. Submit the IAMC export

On the login node with the unified environment loaded, check the SIF,
runtime and reporting dependencies:

```bash
source "$TOOLDIR/query-tools/reporting/container.sh"
report_prerequisites
```

The Slurm job runs the full R/Java and BaseX checks automatically.
The scenario template must enable database output, for example:

```xml
<Value write-output="1" append-scenario-name="0" name="xmldb-location">./db/database_basexdb</Value>
```

Use a model-matching template and batch, adding `--postprocess gcamreport`
to the RUN entry point:

```bash
bash "$TOOLDIR/run-pipeline.sh" --postprocess gcamreport \
    /absolute/path/to/template.xml \
    /absolute/path/to/batch.xml
```

See [RUN](2-Run-EN#24-start-the-pipeline) for prompts, scenario counts and
shared run rules.

<details>
<summary>Validated China SSP1 + SSP2 four-line example</summary>

The prepared workspace has
`configuration-sets/config/events/1013/record_1013_china.setup`:

```bash
export GCAMDIR=/lustre/home/2501112459/Desktop/GCAM_Workspace/gcam-hpc-PKU/gcam-china-dev
/lustre/home/2501112459/Desktop/GCAM_Workspace/gcam-hpc-PKU/gcam-hpc-tools/run-pipeline.sh --postprocess gcamreport \
    /lustre/home/2501112459/Desktop/GCAM_Workspace/gcam-hpc-PKU/gcam-hpc-tools/configuration-sets/config/events/1013/v82_china_default_template.xml \
    /lustre/home/2501112459/Desktop/GCAM_Workspace/gcam-hpc-PKU/gcam-hpc-tools/configuration-sets/config/events/1013/batch_china_ssp1_ssp2_1013.xml
```

The template uses China's default configuration and the batch contains
`GCAM_China_SSP1` and `GCAM_China_SSP2`. The memo and XMLs are local files in
Git-ignored `events/`; a fresh clone does not include them. Reuse them in the
prepared workspace or supply your own files.

This case produced 117 variables per scenario and 234 merged rows, with
20 year columns from 2005 to 2100, including the 2021 calibration year.
Those counts are specific to this case.

</details>

## 4. Check the IAMC CSVs

```text
gcam-scratch/output/run_<timestamp>/
├── out_iamc_<index>/
│   ├── report.log
│   └── iamc.csv
└── IAMC_Final_<merge-jobid>.csv
```

The header is `Model,Scenario,Region,Variable,Unit,<years>`. The shell merge
job checks matching headers, keeps one header and concatenates each
scenario's rows. Non-finite values in some China capacity calculations are
written as blank cells.

See [RUN status and results](2-Run-EN#26-monitor-and-collect-results) for
job logs, convergence checks and database retention.

## 5. Common issues

| Issue | Action |
| --- | --- |
| SIF or runtime unavailable | Check the absolute `GCAMREPORT_SIF` path, compute-node access and `GCAMREPORT_MODULE` |
| Empty China submodule | Initialize the submodules as described in [BUILD](1-Build-EN#11-initialize-the-repository-and-download-source) |
| Missing `RunMIQuery` | Check `build-tools/libs/jars/` and any custom `GCAMREPORT_MI_JAR`; normally use the SIF's default JAR |
| Unsupported core mapping | Check the mapping versions printed by Slurm preflight and select a matching SIF |
| Different CSV headers | Use consistent configuration and year columns within the batch, then re-export and merge |
| Reporting failure | Start with the first error in `out_iamc_<index>/report.log` |
