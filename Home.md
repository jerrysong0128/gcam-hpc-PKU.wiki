# gcam-hpc-PKU Wiki

<img src="images/gcam-hpc-tutorial-Run-title.png" alt="GCAM-HPC 并行情景运行" width="1000">

本 Wiki 说明如何在北京大学高性能计算平台上完成 GCAM 的
**BUILD → RUN → QUERY** 三段流程。

English: [Home-EN](Home-EN) | [Build-EN](1-Build-EN) | [Run-EN](2-Run-EN) | [Query-EN](3-Query-EN)

## BUILD

[准备 GCAM 环境并编译模型](1-Build)。

## RUN

[配置情景 batch、提交 Slurm 作业并查看状态](2-Run)。

## QUERY

选择查询输出方式：

- [Option 1: GCAM QUERY（默认）](3-Query#option-1-gcam-query-default)：自选查询，输出查询 CSV。
- [Option 2: gcamreport](gcamreport)：准备 reporting SIF，输出 IAMC CSV。

两种方式的参数和结果文件对照见 [QUERY 页面](3-Query)。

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

`gcam-runjob-log/` 和 `gcam-scratch/{input,output}/` 只在 Git 中保留空目录。
运行产物、测试文件及用户生成的 `user_batch_queries/queries-*.xml` 不上传
GitHub。

## 致谢

本仓库基于弗吉尼亚大学 [Jay Fuhrman 的前期工作
`gcam-hpc-starterpack`](https://github.com/jayfuhrman/gcam-hpc-starterpack)
构建，在此对他的原创项目表示感谢。
