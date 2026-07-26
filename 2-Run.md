[Home](Home)  
Step-1: [编译](1-Build) · Step-2: [运行](2-Run) · Step-3: [查询](3-Query)

English: [Run-EN](2-Run-EN)

# 2. 运行 GCAM

<img src="images/gcam-hpc-tutorial-Run-title.png" alt="GCAM-HPC 并行情景运行" width="1000">

## 2.1 先配置 QUERY

RUN 会对每个情景执行同一组预先写好的 QUERY。因此，提交任务前必须先完成
[QUERY 配置](3-Query)，并确认：

- `query-tools/user_batch_queries/queries-<timestamp>.xml` 已生成。
- `user_batch_queries/modelinterface-batch.xml` 的 `<queryFile>` 指向该文件。

## 2.2 加载环境

```sh
cd /absolute/path/to/gcam-hpc-PKU
source gcam-hpc-tools/build-tools/environment.sh
```

环境脚本会设置 `GCAMDIR`、`TOOLDIR`、`SCRATCHDIR` 和当前集群的
`SLURM_TEMPLATE`。

## 2.3 选择配置

仓库默认提供：

- `configuration-sets/config/v82_default/v82_default_scenario_components.xml`
- `configuration-sets/config/v82_default/v82_default_batch_2.xml`

无参数运行时使用这两个文件。自定义情景时，应复制并修改模板与 batch XML，
并保证每个情景具有不同的 `scenarioName`。

## 2.4 启动 pipeline

使用默认配置：

```sh
"$TOOLDIR/run-pipeline.sh"
```

显式指定配置：

```sh
"$TOOLDIR/run-pipeline.sh" \
  "$TOOLDIR/configuration-sets/config/v82_default/v82_default_scenario_components.xml" \
  "$TOOLDIR/configuration-sets/config/v82_default/v82_default_batch_2.xml"
```

脚本会询问是否生成情景、并行任务数以及是否提交 Slurm。

## 2.5 pipeline 做什么

1. 将 GCAM `input/`、`user_batch_queries/` 和 GCAM 自带 query 定义同步到
   `gcam-scratch/`。
2. `generate-scenarios.sh` 调用 `parse-scenario-batch.pl`，为每个情景生成
   `*_N.xml`。
3. 根据 cluster profile 选择 WM1/WM2 Slurm 模板，生成
   `run-tools/slurm-templates/generated-run.slurm`。
4. 每个 Slurm task 通过 `run-task-wrapper.exe` 调用 `run-scenario.sh`。
5. `run-scenario.sh` 创建独立的 `exe_N/`，运行 `gcam.exe`，随后执行
   ModelInterface QUERY。
6. RUN 成功后，Slurm 以 `afterok` 依赖启动 `merge-query-results.sh`，
   收集并合并所有 CSV。

## 2.6 查看状态和结果

```sh
squeue -u "$(whoami)"
bash "$TOOLDIR/run-tools/monitor-jobs.sh"
```

日志写入 `gcam-runjob-log/`。结果位于：

```text
gcam-scratch/output/run_YYYYmmdd_HHMMSS/
├── output_<task>.txt
├── out_query_<task>/
└── Final_<merge-jobid>.csv
```

## 2.7 常见问题

- 未在 RUN 前生成 QUERY XML，或 `modelinterface-batch.xml` 指向旧文件名。
- 工作区同时存在多个 `gcam-*` 源码目录，导致自动识别拒绝继续。
- cluster profile 选择错误，Slurm partition、module 或依赖路径不匹配。
- batch XML 的 `<ComponentSet>` 或 `<FileSet>` 配置不完整。
