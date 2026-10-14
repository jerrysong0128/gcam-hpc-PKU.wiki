[Home](Home)  
Step-1: [编译](1-Build) · Step-2: [运行](2-Run) · Step-3: [查询](3-Query)

English: [Query-EN](3-Query-EN)

# 3. QUERY：查询输出与合并

<img src="images/gcam-hpc-tutorial-Run-query.png" alt="GCAM-HPC QUERY 输出与合并" width="1000">

QUERY 把情景数据库转换为 CSV 并合并结果。gcam-core 和 GCAM-China
都支持以下两种选项；提交 RUN 前先完成所选选项的配置。

| 选项 | RUN 参数 | 合并结果 |
| --- | --- | --- |
| [Option 1: GCAM QUERY（默认）](#option-1-gcam-query-default) | 省略 `--postprocess`，或使用 `--postprocess query` | `Final_<merge-jobid>.csv` |
| [Option 2: gcamreport](#option-2-gcamreport) | `--postprocess gcamreport` | `IAMC_Final_<merge-jobid>.csv` |

## Option 1: GCAM QUERY (default)

使用 ModelInterface 和预先配置的 QUERY XML 查询数据库。按以下步骤配置。

### 生成 QUERY XML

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

### 配置 ModelInterface

编辑：

```text
gcam-hpc-tools/query-tools/user_batch_queries/modelinterface-batch.xml
```

使 `<queryFile>` 指向刚生成的文件，例如：

```xml
<queryFile>../output/xmldb_queries/queries-20260726-110822.xml</queryFile>
```

这里使用的是同步到 scratch 后的相对路径。提交 RUN 前应检查文件名完全一致。

### 自动执行和合并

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

### 常见问题

- 提交 RUN 前未生成 QUERY XML，或 `modelinterface-batch.xml` 的 `<queryFile>`
  未更新为新文件名。
- query 或 region 名称与定义文件不一致。
- `build-tools/libs/jars/` 未正确解压，ModelInterface classpath 不完整。
- GCAM 未生成可查询的 XMLDB。

## Option 2: gcamreport

直接导出 IAMC CSV，无需 Option 1 的 QUERY XML。
按 [gcamreport 独立说明](gcamreport)准备 SIF、配置报告并提交任务。
