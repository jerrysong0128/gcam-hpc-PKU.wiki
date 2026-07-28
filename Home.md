# gcam-hpc-PKU Wiki

<img src="images/gcam-hpc-tutorial-Run-title.png" alt="GCAM-HPC 并行情景运行" width="1000">

本 Wiki 说明如何在北京大学高性能计算平台上完成 GCAM 的
**BUILD → QUERY 配置 → RUN → CSV 合并**流程。

English: [Home-EN](Home-EN) | [Build-EN](1-Build-EN) | [Run-EN](2-Run-EN) | [Query-EN](3-Query-EN)

## 阅读顺序

1. [编译 GCAM](1-Build)
2. [运行 GCAM](2-Run)
3. [配置和执行 QUERY](3-Query)

注意：QUERY 必须在 RUN 之前配置好。`run-pipeline.sh` 会把同一组 QUERY
同步到 scratch，每个情景完成模型运行后执行一次 QUERY，最后自动合并所有
CSV。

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
