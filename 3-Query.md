[Home](Home)  
Step-1: [编译](1-Build) · Step-2: [运行](2-Run) · Step-3: [查询](3-Query)

English: [Query-EN](3-Query-EN)

# 3. 配置和执行 QUERY

<img src="images/gcam-hpc-tutorial-Run-query.png" alt="GCAM-HPC QUERY 输出与合并" width="1000">

本页适用于默认 `--postprocess query`。gcam-core 和 GCAM-China 都可选择
[`--postprocess gcamreport`](gcamreport) 导出 IAMC CSV，使用同一容器和 R 配置，
无需本页的 QUERY XML 生成步骤。

## 3.1 QUERY 必须先于 RUN

QUERY 不是运行结束后才临时选择。提交 `run-pipeline.sh` 之前必须：

1. 选择 queries 和 regions，生成 QUERY XML。
2. 在 `modelinterface-batch.xml` 中指定该 XML。

pipeline 会把这组配置同步到 scratch。每个情景的 `gcam.exe` 返回后，
`run-scenario.sh` 都会执行一次 ModelInterface，并生成该情景的 CSV。

## 3.2 生成 QUERY XML

编辑：

```text
gcam-hpc-tools/query-tools/batch_query_generator/query-config.yaml
```

设置 `selected_regions` 和 `selected_queries`，然后运行：

```sh
cd "$TOOLDIR/query-tools/batch_query_generator"
python3 build_queries.py query-config.yaml
```

查询定义来自：

```text
query-definitions/main-queries.xml
query-definitions/share-weight-query.xml
```

默认输出为：

```text
query-tools/user_batch_queries/queries-YYYYmmdd-HHMMSS.xml
```

也可以使用 `interactive-query-builder.ipynb`。Python CLI、普通 widget 和
checkbox widget 都使用相同的 `user_batch_queries/` 输出目录。

`queries-*.xml` 是用户本地配置，已被 Git 忽略，不会上传 GitHub。

## 3.3 配置 ModelInterface

编辑：

```text
gcam-hpc-tools/query-tools/user_batch_queries/modelinterface-batch.xml
```

使 `<queryFile>` 指向刚生成的文件，例如：

```xml
<queryFile>../output/xmldb_queries/queries-20260726-110822.xml</queryFile>
```

这里使用的是同步到 scratch 后的相对路径。提交 RUN 前应检查文件名完全一致。

## 3.4 自动执行和合并

`run-pipeline.sh` 将 `user_batch_queries/` 同步到：

```text
gcam-scratch/output/xmldb_queries/
```

每个情景在 `exe_N/inter_query/` 中写出 CSV。RUN 成功后，
`merge-query-results.sh` 将其复制到：

```text
gcam-scratch/output/run_YYYYmmdd_HHMMSS/out_query_N/
```

并合并为：

```text
Final_<merge-jobid>.csv
```

## 3.5 常见问题

- `modelinterface-batch.xml` 仍指向旧 timestamp。
- 生成了 QUERY XML，但在 RUN 前没有更新 `<queryFile>`。
- query 或 region 名称与定义文件不一致。
- `build-tools/libs/jars/` 未正确解压，ModelInterface classpath 不完整。
- GCAM 未生成可查询的 XMLDB。
