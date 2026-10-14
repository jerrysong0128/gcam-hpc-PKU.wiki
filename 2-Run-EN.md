[Home-EN](Home-EN)  
Step-1: [Build](1-Build-EN) · Step-2: [Run](2-Run-EN) · Step-3: [Query](3-Query-EN)

中文: [运行](2-Run)

# 2. Run GCAM

<img src="images/gcam-hpc-tutorial.png" alt="GCAM-HPC parallel scenario runs" width="1000">

`run-pipeline.sh` submits a scenario batch and executes the selected QUERY
after each model run. The commands below use default Option 1; IAMC output
uses `--postprocess gcamreport`.

## 2.1 Select QUERY first

Before submission, configure [QUERY Option 1 or Option 2](3-Query-EN).

## 2.2 Load the environment

Reuse the [workspace, cluster and model settings from BUILD](1-Build-EN)
and load the environment in the current terminal:

```sh
source "$GCAM_HPC_WORKSPACE/gcam-hpc-tools/build-tools/environment.sh"
```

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

1. Synchronizes inputs to the existing `gcam-scratch/input` and generates
   a configuration for each scenario.
2. Runs model scenarios in parallel through Slurm, then executes the selected
   QUERY after each scenario.
3. After RUN succeeds, starts the CSV merge job with an `afterok` dependency.

## 2.6 Monitor and collect results

```sh
squeue -u "$(whoami)"
bash "$TOOLDIR/run-tools/monitor-jobs.sh"
```

Output is under `gcam-scratch/output/run_<timestamp>/`. See
[GCAM QUERY](3-Query-EN#automatic-execution-and-merge) or
[gcamreport](gcamreport-EN#4-check-the-iamc-csvs) for CSV paths.
Slurm logs are `gcam-runjob-log/gcamRunjob.<RUN_JOB_ID>.out` and
`gcam-runjob-log/gcamCatCSV.<MERGE_JOB_ID>.out`.

For gcamreport, `model_status_<index>.txt` in the output directory records model status. A GCAM
exit code of `1` with a completion marker and an explicit unsolved-period
summary can still export its completed database. Reporting success does not
establish convergence; check that status file and `output_<index>.txt` before
using the results. Crashes and incomplete runs stop before reporting.

Successful merging normally removes scenario databases and generated
configurations, retaining input and output. Export `GCAM_KEEP_SCRATCH=1`
before submission to retain databases; unset it for normal cleanup. Ctrl-C
stops the queue display after submission; submitted jobs continue.

## 2.7 Common issues

- Multiple matching `gcam-*` source directories make auto-detection stop.
- The wrong cluster profile causes Slurm partition, module or dependency path
  mismatches.
- The batch XML has an incomplete `<ComponentSet>` or `<FileSet>`.
- A merge job waiting on `Dependency` is normal during RUN;
  `DependencyNeverSatisfied` after a failure requires checking the RUN log first.
