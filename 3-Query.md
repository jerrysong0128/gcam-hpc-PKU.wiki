[Home](Home)  
Step-1: [如何在 HPC 上编译 GCAM](1-Build)  
Step-2: [如何在 HPC 上运行 GCAM](2-Run)  
Step-3: [如何查询 GCAM 输出](3-Query)

English: [Home-EN](Home-EN) | [Build-EN](1-Build-EN) | [Run-EN](2-Run-EN) | [Query-EN](3-Query-EN)

本页说明如何生成 query XML，并在运行结束后把结果收集成 CSV。

# 3. 查询 GCAM 输出

<img src="images/GCAM-PKU-HPC-Query.drawio.png" alt="GCAM-PKU-HPC-Query Diagram" width="800">

## 3.1 这一步在做什么

GCAM 运行结束后，`run_model.sh` 会调用 ModelInterface，根据 query XML 把数据库内容导出为 CSV。
因此，query 阶段只做两件事：

1. 生成需要的 query XML
2. 把这个 XML 的路径写入 `xmldb_batch.xml`

## 3.2 生成 user batch queries

<img src="images/create_batch_query_generator.png" alt="GCAM-PKU-HPC-Query Generator" width="800">

仓库里有两个入口：

- `gcam-hpc-tools/query-tools/batch_query_generator/create_batch_query_generator.ipynb`
- `gcam-hpc-tools/query-tools/batch_query_generator/create_batch_query_tools.py`

这两个入口做的是同一件事：根据 query 定义和 region 列表生成 `output_queries_<timestamp>.xml`。

常见做法是：

1. 从 `gcam-hpc-tools/query-tools/batch_query_generator/queries_xml/` 里选择 query 定义
2. 使用 `gcam-hpc-tools/run-tools/SPA_mapping/SPA_mapping.csv` 读取 region 列表
3. 在 notebook 中选择 queries 和 regions
4. 输出到 `gcam-hpc-tools/query-tools/user_batch_queries/`

`create_batch_query_tools.py` 里已有这些关键函数：

- `read_regions_from_csv(...)`
- `build_query_xml(...)`
- `select_queries_and_regions(...)`

如果只是要快速调整 query，通常改 `queries_xml/Main_queries.xml` 或 `queries_xml/shrwt_query.xml` 中对应的 `<supplyDemandQuery>` 即可。

## 3.3 接入运行流程

`run-tools/run_model.sh` 会把 `query-tools/user_batch_queries/` 同步到 scratch 的 `output/xmldb_queries/`。
因此，`xmldb_batch.xml` 中的 `<queryFile>` 必须指向那个目录里的文件。

例如：

```xml
<queryFile>../output/xmldb_queries/output_queries_20251017_140554.xml</queryFile>
```

如果重新生成了新的 query XML，可以有两种处理方式：

1. 直接把 `<queryFile>` 改成新的 timestamp 文件名
2. 把新文件重命名为固定文件名，例如 `output_queries_all.xml`

仓库里的 `gcam-hpc-tools/query-tools/user_batch_queries/xmldb_batch.xml` 是现成样例，只需要把文件名改成自己的即可。

## 3.4 结果下载

`run_model.sh` 会在每个 task 的 `inter_query/` 目录里生成 CSV，然后 `cat_queries.sh` 会把所有 task 的 CSV 合并成一个总文件。

最终结果通常在：

- `gcam-scratch/output/run_YYYYmmdd_HHMMSS/out_query_<task>/`
- `gcam-scratch/output/run_YYYYmmdd_HHMMSS/Final_<jobid>.csv`

如果只需要某个 task 的结果，就到对应的 `out_query_<task>` 目录里找。

## 3.5 常见问题

- `xmldb_batch.xml` 里的 `queryFile` 还指向旧文件名。
- `user_batch_queries/` 中已有文件，但 `master.sh` 运行时没有同步到 scratch。
- 选择了 query，但没有选对应的 region，结果看起来是空的。
- query XML 格式不完整，ModelInterface 无法解析。
