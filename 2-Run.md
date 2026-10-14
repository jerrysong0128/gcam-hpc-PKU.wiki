[Home](Home)  
Step-1: [编译](1-Build) · Step-2: [运行](2-Run) · Step-3: [查询](3-Query)

English: [Run-EN](2-Run-EN)

# 2. 运行 GCAM

<img src="images/gcam-hpc-tutorial-cn.png" alt="GCAM-HPC 并行情景运行" width="1000">

本页介绍 BUILD → RUN → QUERY 中的 RUN 入口。查询输出有
[Option 1：GCAM QUERY（默认）和 Option 2：gcamreport](3-Query)，两者使用
同一个 `run-pipeline.sh`。下面的命令和结果示例采用默认 Option 1。

## 2.1 先配置 QUERY

提交任务前先按 [QUERY 页面](3-Query)选择并配置输出方式。
Option 1 使用同一组预先写好的 QUERY，需要确认：

- `query-tools/user_batch_queries/queries-<timestamp>.xml` 已生成。
- `user_batch_queries/modelinterface-batch.xml` 的 `<queryFile>` 指向该文件。

Option 2 需要先准备 reporting SIF 和 `report-config.R`，提交时加
`--postprocess gcamreport`；具体配置见 [QUERY → Option 2](3-Query#option-2-gcamreport)。

## 2.2 加载环境

```sh
export GCAM_HPC_WORKSPACE=/absolute/path/to/gcam-hpc-PKU
export GCAMDIR="$GCAM_HPC_WORKSPACE/gcam-core"  # 或 gcam-china-dev
source "$GCAM_HPC_WORKSPACE/gcam-hpc-tools/build-tools/environment.sh"
```

环境脚本会设置 `GCAMDIR`、`TOOLDIR`、`SCRATCHDIR` 和当前集群的
`SLURM_TEMPLATE`。

## 2.3 选择配置

仓库默认提供：

- `configuration-sets/config/v82_default/v82_default_scenario_components.xml`
- `configuration-sets/config/v82_default/v82_default_batch_2.xml`

无参数运行时使用这两个 core 8.2 文件。China 应显式传入与模型匹配的
模板与 batch XML，不能把 core 默认配置直接用于 China。自定义情景时，
复制并修改对应 XML，保证每个情景具有不同的 `scenarioName`。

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

依次输入 `y` → `y` → 情景数量 → `y`。数量 `N` 只运行前 `N` 个生成的
情景，并非对完整 batch 设置并发上限；同一工作区同时只运行一套 pipeline。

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
