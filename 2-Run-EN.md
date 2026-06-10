[Home-EN](Home-EN)  
Step-1: [How to build GCAM on HPC](1-Build-EN)  
Step-2: [How to run GCAM on HPC](2-Run-EN)  
Step-3: [How to query GCAM output on HPC](3-Query-EN)

中文: [Home](Home) | [编译](1-Build) | [运行](2-Run) | [查询](3-Query)

This page explains how to submit GCAM to PKU HPC with `master.sh`.

# 2. Run GCAM

## 2.1 Prepare the run environment

Run-time execution uses `GCAM_HPC_WORKSPACE`, which must point to the repository root.

```sh
export GCAM_HPC_WORKSPACE=/path/to/gcam-hpc-PKU
source gcam-hpc-tools/gcam_workspace.setup
```

`gcam_workspace.setup` ships with the author's absolute path. After copying the repository to another machine, change it to your own path.

If the first `source` line in `master.sh` still points to the author's `/lustre/...` path, update it to the `gcam_workspace.setup` file on your system.

## 2.2 Choose the configuration files

The repository includes one default configuration pair:

- `gcam-hpc-tools/configuration-sets/config/v82_default/v82_default_scenario_components.xml`
- `gcam-hpc-tools/configuration-sets/config/v82_default/v82_default_batch_2.xml`

If you do not pass arguments, `master.sh` uses these files by default.
If you want to run your own scenario, copy the XML files and edit the `<Value>` paths and batch combination.

## 2.3 Submit the run

The simplest option is to run the script from the repository root:

```sh
bash gcam-hpc-tools/master.sh
```

You can also pass the configuration and batch files explicitly:

```sh
bash gcam-hpc-tools/master.sh \
  gcam-hpc-tools/configuration-sets/config/v82_default/v82_default_scenario_components.xml \
  gcam-hpc-tools/configuration-sets/config/v82_default/v82_default_batch_2.xml
```

The script asks three questions:

1. Whether to generate permutations
2. How many tasks to run at the same time
3. Whether to submit with `sbatch` immediately

If you answer `y`, the script calls `permutator.sh`, generates `gcam.slurm`, and then submits the job.

## 2.4 What the run flow does

`master.sh` follows this sequence:

- Sync `gcam-core/input` and `query-tools/user_batch_queries` to scratch
- Use `permutator.sh` to generate per-scenario configuration files from the batch XML
- Build `gcam.slurm` from `run-template/gcam_template_WM2.slurm` or the matching template
- Submit the run with `sbatch`
- Submit `cat_queries.sh` to merge the query CSV files into one result file

`run-tools/run_model.sh` is the script that actually runs `gcam.exe` and `ModelInterface.InterfaceMain` for each task.

## 2.5 Check run status

You can inspect the Slurm queue directly:

```sh
squeue -u $(whoami)
```

The repository also provides a polling script:

```sh
bash gcam-hpc-tools/run-tools/watch_pbs.sh
```

## 2.6 Output location

Each run creates a timestamped output directory:

`gcam-scratch/output/run_YYYYmmdd_HHMMSS`

Typical files include:

- `output_<task>.txt`: standard output for each task
- `out_query_<task>/`: query CSV files for each task
- `Final_<jobid>.csv`: merged output from `cat_queries.sh`

If you only need one task, inspect the matching `out_query_<task>` directory.

## 2.7 Common issues

- `gcam_workspace.setup` was not updated to your own absolute path.
- `master.sh` still points to the author's `/lustre/...` path.
- The wrong WM1 or WM2 template was selected, which causes partition, module, or resource mismatches.
- `xmldb_batch.xml` still points to an old query filename.
- `permutator.sh` produced incomplete configuration files, usually because the batch XML has a problem in `<ComponentSet>` or `<FileSet>`.
