[Home](Home)  
Step-1: [编译](1-Build) · Step-2: [运行](2-Run) · Step-3: [查询](3-Query)

English: [Run-EN](2-Run-EN)

# 2. 运行 GCAM

<img src="images/gcam-hpc-tutorial-cn.png" alt="GCAM-HPC 并行情景运行" width="1000">

`run-pipeline.sh` 提交情景 batch，并在模型完成后自动执行所选 QUERY。
下面的命令采用默认 Option 1；IAMC 输出使用 `--postprocess gcamreport`。

## 2.1 先选择 QUERY

提交前完成 [QUERY 页面的 Option 1 或 Option 2 配置](3-Query)。

## 2.2 加载环境

沿用 [BUILD 中的工作区、集群和模型设置](1-Build)，在当前终端加载统一环境：

```sh
source "$GCAM_HPC_WORKSPACE/gcam-hpc-tools/build-tools/environment.sh"
```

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

1. 同步输入到原有 `gcam-scratch/input`，生成每个情景的配置。
2. Slurm 并行运行模型，并在每个情景完成后执行所选 QUERY。
3. RUN 成功后，以 `afterok` 依赖启动合并作业，收集并合并 CSV。

## 2.6 查看状态和结果

```sh
squeue -u "$(whoami)"
bash "$TOOLDIR/run-tools/monitor-jobs.sh"
```

输出位于 `gcam-scratch/output/run_<timestamp>/`。CSV 路径见
[GCAM QUERY](3-Query#自动执行和合并) 或 [gcamreport](gcamreport#4-查看-iamc-csv)。
Slurm 日志为 `gcam-runjob-log/gcamRunjob.<RUN_JOB_ID>.out` 和
`gcam-runjob-log/gcamCatCSV.<MERGE_JOB_ID>.out`。

使用 gcamreport 时，模型状态另存为 `model_status_<index>.txt`。GCAM 返回 `1`，但有
完成标记和明确的未收敛期汇总时，仍可导出已完成数据库。报告成功不代表
模型收敛，使用结果前应检查该文件和 `output_<index>.txt`；崩溃或未完成
运行会阻止报告。

合并成功后通常清理情景数据库和生成配置，保留 input 和输出。
需要保留数据库时，提交前 `export GCAM_KEEP_SCRATCH=1`；恢复默认清理用
`unset GCAM_KEEP_SCRATCH`。提交后 Ctrl-C 只结束队列显示，已提交作业继续运行。

## 2.7 常见问题

- 工作区同时存在多个 `gcam-*` 源码目录，导致自动识别拒绝继续。
- cluster profile 选择错误，Slurm partition、module 或依赖路径不匹配。
- batch XML 的 `<ComponentSet>` 或 `<FileSet>` 配置不完整。
- merge 显示 `Dependency`：RUN 尚未完成；失败后的 `DependencyNeverSatisfied` 需先排查 RUN 日志。
