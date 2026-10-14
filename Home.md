# gcam-hpc-PKU Wiki

<img src="images/gcam-hpc-tutorial-Run-title.png" alt="GCAM-HPC 并行情景运行" width="1000">

本 Wiki 说明如何在北京大学高性能计算平台上完成 GCAM 的
**BUILD → RUN → QUERY** 三段流程。QUERY 提供默认 GCAM QUERY 和
gcamreport 两种选项。

English: [Home-EN](Home-EN) | [Build-EN](1-Build-EN) | [Run-EN](2-Run-EN) | [Query-EN](3-Query-EN)

## BUILD

按[编译页面](1-Build)准备环境并编译 GCAM。
首次 clone 使用 `--recurse-submodules`；更新后在仓库根目录执行
`git submodule update --init --recursive`，确保两个 reporting 目录已填充。

## RUN

按[运行页面](2-Run)提交情景 batch。提交前先完成下面 QUERY 所选选项的配置；
pipeline 会在模型运行后自动执行查询并合并 CSV。

## QUERY

按[查询页面](3-Query)选择输出方式：

| 选项 | 适用模型 | 配置与结果 |
| --- | --- | --- |
| [Option 1: GCAM QUERY（默认）](3-Query#option-1-gcam-query-default) | gcam-core / gcam-china | 配置 QUERY XML，合并为 `Final_<jobid>.csv` |
| [Option 2: gcamreport](3-Query#option-2-gcamreport) | gcam-core / gcam-china | 同一 SIF 和 `report-config.R`，合并为 `IAMC_Final_<jobid>.csv` |

gcamreport 是 QUERY 的 Option 2，其[独立页面](gcamreport)集中说明环境配置、
容器准备和提交命令。选择 `--postprocess gcamreport` 后，China 自动调用其
reporting 子模块的 R 代码；core 使用 gcamreport 包。两者都输出 IAMC CSV
并由 shell 合并，无需先生成原生 QUERY XML。当前 China CSV 是全国汇总。

## 当前目录结构

```text
gcam-hpc-PKU/
├── gcam-core/ 或 gcam-china-*/
├── gcam-hpc-tools/
│   ├── build-tools/
│   │   ├── environment.sh
│   │   ├── gcam-hpc-pku-libs.zip
│   │   └── libs/                    # 本地解压生成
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

统一环境入口是 `gcam-hpc-tools/build-tools/environment.sh`。它根据
`gcam-*/cvs/objects/build/linux` 自动识别 GCAM 源码目录，并加载
`build-tools/profiles/<cluster>.profile`。

`gcam-runjob-log/` 和 `gcam-scratch/{input,output}/` 只在 Git 中保留空目录。
运行产物、测试文件及用户生成的 `user_batch_queries/queries-*.xml` 不上传
GitHub。

## 致谢

本仓库基于弗吉尼亚大学 [Jay Fuhrman 的前期工作
`gcam-hpc-starterpack`](https://github.com/jayfuhrman/gcam-hpc-starterpack)
构建，在此对他的原创项目表示感谢。
