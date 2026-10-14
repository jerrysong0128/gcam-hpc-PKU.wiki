[Home-EN](Home-EN)  
Step-1: [Build](1-Build-EN) · Step-2: [Run](2-Run-EN) · Step-3: [Query](3-Query-EN)

中文: [运行](2-Run)

# 2. Run GCAM

<img src="images/gcam-hpc-tutorial.png" alt="GCAM-HPC parallel scenario runs" width="1000">

This page covers RUN within BUILD → RUN → QUERY. The two
[QUERY options: GCAM QUERY (default) and gcamreport](3-Query-EN) use the same
`run-pipeline.sh` entry point. The command and result examples below use
default Option 1.

## 2.1 Configure QUERY first

Before submitting jobs, select and configure an output option on the
[QUERY page](3-Query-EN). Option 1 uses the same prepared QUERY set for every
scenario; confirm:

- `query-tools/user_batch_queries/queries-<timestamp>.xml` exists.
- `<queryFile>` in `user_batch_queries/modelinterface-batch.xml` points to it.

For Option 2, prepare the reporting SIF and `report-config.R`, then add
`--postprocess gcamreport` when submitting. See [QUERY → Option 2](3-Query-EN#option-2-gcamreport)
for the configuration.

## 2.2 Load the environment

```sh
export GCAM_HPC_WORKSPACE=/absolute/path/to/gcam-hpc-PKU
export GCAMDIR="$GCAM_HPC_WORKSPACE/gcam-core"  # or gcam-china-dev
source "$GCAM_HPC_WORKSPACE/gcam-hpc-tools/build-tools/environment.sh"
```

The environment sets `GCAMDIR`, `TOOLDIR`, `SCRATCHDIR` and the selected
cluster's `SLURM_TEMPLATE`.

## 2.3 Select configurations

The bundled defaults are:

- `configuration-sets/config/v82_default/v82_default_scenario_components.xml`
- `configuration-sets/config/v82_default/v82_default_batch_2.xml`

Running without arguments selects this core 8.2 pair. For China, explicitly
pass a model-matching template and batch. For custom scenarios, copy and
edit those XML files and assign every scenario a distinct
`scenarioName`.

## 2.4 Start the pipeline

Use the defaults:

```sh
"$TOOLDIR/run-pipeline.sh"
```

Or pass both files explicitly:

```sh
"$TOOLDIR/run-pipeline.sh" \
  "$TOOLDIR/configuration-sets/config/v82_default/v82_default_scenario_components.xml" \
  "$TOOLDIR/configuration-sets/config/v82_default/v82_default_batch_2.xml"
```

Answer `y` → `y` → scenario count → `y`. A count of `N` runs the first `N`
generated scenarios; it does not queue the rest of a larger batch. Run one
pipeline at a time in each workspace.

## 2.5 What the pipeline does

1. Synchronizes GCAM `input/`, `user_batch_queries/` and the shipped query
   definitions into `gcam-scratch/`.
2. `generate-scenarios.sh` calls `parse-scenario-batch.pl` and writes one
   `*_N.xml` per scenario.
3. Selects the WM1/WM2 Slurm template through the cluster profile and writes
   `run-tools/slurm-templates/generated-run.slurm`.
4. Each Slurm task calls `run-scenario.sh` through `run-task-wrapper.exe`.
5. `run-scenario.sh` creates an isolated `exe_N/`, runs `gcam.exe`, and then
   executes the ModelInterface QUERY.
6. After a successful RUN job, Slurm starts `merge-query-results.sh` with an
   `afterok` dependency to collect and merge all CSV files.

## 2.6 Monitor and collect results

```sh
squeue -u "$(whoami)"
bash "$TOOLDIR/run-tools/monitor-jobs.sh"
```

Logs are written to `gcam-runjob-log/`. Results are stored under:

```text
gcam-scratch/output/run_YYYYmmdd_HHMMSS/
├── output_<task>.txt
├── out_query_<task>/
└── Final_<merge-jobid>.csv
```

## 2.7 Common issues

- QUERY XML was not generated before RUN, or `modelinterface-batch.xml` points
  to an old filename.
- Multiple matching `gcam-*` source directories make auto-detection stop.
- The wrong cluster profile causes Slurm partition, module or dependency path
  mismatches.
- The batch XML has an incomplete `<ComponentSet>` or `<FileSet>`.
