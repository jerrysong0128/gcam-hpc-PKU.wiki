[Home](Home)  
Step-1: [如何在 HPC 上编译 GCAM](1-Build)  
Step-2: [如何在 HPC 上运行 GCAM](2-Run)  
Step-3: [如何查询 GCAM 输出](3-Query)

English: [Home-EN](Home-EN) | [Build-EN](1-Build-EN) | [Run-EN](2-Run-EN) | [Query-EN](3-Query-EN)

本页说明如何使用 `master.sh` 将 GCAM 提交到 PKU HPC 运行。

# 2. 运行 GCAM

## 2.1 准备运行环境

运行阶段使用 `GCAM_HPC_WORKSPACE`，它必须指向 `gcam-hpc-PKU` 仓库根目录。

```sh
export GCAM_HPC_WORKSPACE=/path/to/gcam-hpc-PKU
source gcam-hpc-tools/gcam_workspace.setup
```

`gcam_workspace.setup` 默认写的是作者自己的绝对路径。复制到其他机器后，先改成你自己的路径。

如果 `master.sh` 第一行 `source` 的还是作者机器上的 `/lustre/...` 路径，也要改成你本地对应的 `gcam_workspace.setup`。

## 2.2 选择配置文件

仓库提供了一套默认配置：

- `gcam-hpc-tools/configuration-sets/config/v82_default/v82_default_scenario_components.xml`
- `gcam-hpc-tools/configuration-sets/config/v82_default/v82_default_batch_2.xml`

如果不传参数，`master.sh` 会默认使用这两个文件。
如果要跑自己的场景，就复制这两个 XML，再改里面的 `<Value>` 路径和 batch 组合。

## 2.3 提交运行

最简单的做法是在仓库根目录直接执行：

```sh
bash gcam-hpc-tools/master.sh
```

也可以显式传入配置文件和 batch 文件：

```sh
bash gcam-hpc-tools/master.sh \
  gcam-hpc-tools/configuration-sets/config/v82_default/v82_default_scenario_components.xml \
  gcam-hpc-tools/configuration-sets/config/v82_default/v82_default_batch_2.xml
```

脚本会依次询问三件事：

1. 是否生成 permutations
2. 这次要同时跑多少个 task
3. 是否立即 `sbatch` 提交

如果输入 `y`，脚本会先调用 `permutator.sh`，再生成 `gcam.slurm`，最后提交运行任务。

## 2.4 运行流程

`master.sh` 的主要流程是：

- 将 `gcam-core/input` 和 `query-tools/user_batch_queries` 同步到 scratch
- 使用 `permutator.sh` 根据 batch XML 生成每个 scenario 的配置文件
- 使用 `run-template/gcam_template_WM2.slurm` 或对应模板拼出 `gcam.slurm`
- 通过 `sbatch` 提交运行
- 再提交 `cat_queries.sh`，把每个 task 的 query CSV 合并成总文件

`run-tools/run_model.sh` 是每个 task 实际执行 `gcam.exe` 和 `ModelInterface.InterfaceMain` 的脚本。

## 2.5 查看运行状态

可以直接查看 Slurm 队列：

```sh
squeue -u $(whoami)
```

仓库里也提供了一个轮询脚本：

```sh
bash gcam-hpc-tools/run-tools/watch_pbs.sh
```

## 2.6 输出位置

每次运行时，`master.sh` 会创建一个带时间戳的输出目录：

`gcam-scratch/output/run_YYYYmmdd_HHMMSS`

常见文件包括：

- `output_<task>.txt`：每个 task 的标准输出
- `out_query_<task>/`：每个 task 的 query CSV
- `Final_<jobid>.csv`：`cat_queries.sh` 合并后的总结果

## 2.7 常见问题

- `gcam_workspace.setup` 没有改成你自己的绝对路径。
- `master.sh` 里还在引用作者机器上的 `/lustre/...` 路径。
- 选错了 WM1 / WM2 的模板，导致 partition、module 或资源申请不对。
- `xmldb_batch.xml` 里的 query 文件名还指向旧的 timestamp。
- `permutator.sh` 生成的配置不完整，通常是 batch XML 的 `<ComponentSet>` 或 `<FileSet>` 有问题。
