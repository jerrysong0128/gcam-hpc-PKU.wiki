[Home](Home)  
Step-1: [How to build GCAM on HPC](1-Build)  
Step-2: [How to run GCAM on HPC](2-Run)  
Step-3: [How to query GCAM output on HPC](3-Query)

这页讲的是如何生成 query XML，并在跑完以后把结果收集成 CSV。

# 3: Query GCAM Output

<img src="images/GCAM-PKU-HPC-Query.drawio.png" alt="GCAM-PKU-HPC-Query Diagram" width="800">

## 3.1 这一步在做什么

GCAM 跑完以后，`run_model.sh` 会调用 ModelInterface，把 database 里的内容按 query XML 导出成 CSV。
所以 query 阶段的核心只有两件事：

1. 生成你想看的 query XML
2. 把这个 XML 的路径接到 `xmldb_batch.xml`

## 3.2 生成 user batch queries

<img src="images/create_batch_query_generator.png" alt="GCAM-PKU-HPC-Query Generator" width="800">

仓库里有两个可用入口：

- `gcam-hpc-tools/query-tools/batch_query_generator/create_batch_query_generator.ipynb`
- `gcam-hpc-tools/query-tools/batch_query_generator/create_batch_query_tools.py`

这两个入口本质上都在做同一件事：用 query 定义和 region 列表生成一个 `output_queries_<timestamp>.xml`。

常见用法是：

1. 从 `gcam-hpc-tools/query-tools/batch_query_generator/queries_xml/` 里选 query 定义
2. 用 `gcam-hpc-tools/run-tools/SPA_mapping/SPA_mapping.csv` 读出 region 列表
3. 在 notebook 里选择 queries 和 regions
4. 输出到 `gcam-hpc-tools/query-tools/user_batch_queries/`

`create_batch_query_tools.py` 里已经有这几个关键函数：

- `read_regions_from_csv(...)`
- `build_query_xml(...)`
- `select_queries_and_regions(...)`

如果你想快速改 query，通常只需要改 `queries_xml/Main_queries.xml` 或 `queries_xml/shrwt_query.xml` 里对应的 `<supplyDemandQuery>` 内容。

## 3.3 把 user batch queries 接到运行流程里

`run-tools/run_model.sh` 会把 `query-tools/user_batch_queries/` 整个同步到 scratch 的 `output/xmldb_queries/`。
所以 `xmldb_batch.xml` 里的 `<queryFile>` 必须指向那个目录里的文件。

例如：

```xml
<queryFile>../output/xmldb_queries/output_queries_20251017_140554.xml</queryFile>
```

如果你重新生成了新的 query XML，有两种做法：

1. 直接把 `<queryFile>` 改成新的 timestamp 文件名
2. 把新文件重命名成一个固定名字，比如 `output_queries_all.xml`

仓库里当前的 `gcam-hpc-tools/query-tools/user_batch_queries/xmldb_batch.xml` 就是一个现成样例，你只要把里面的文件名改成你自己的即可。

## 3.4 跑完以后怎么下载结果

`run_model.sh` 会在每个 task 的 `inter_query/` 目录里生成 CSV，然后 `cat_queries.sh` 会把所有 task 的 CSV 拼成一个总文件。

最终结果通常在：

- `gcam-scratch/output/run_YYYYmmdd_HHMMSS/out_query_<task>/`
- `gcam-scratch/output/run_YYYYmmdd_HHMMSS/Final_<jobid>.csv`

如果你只想拿某个 task 的结果，就去对应的 `out_query_<task>` 里找。

## 3.5 常见问题

- `xmldb_batch.xml` 里的 `queryFile` 还指向旧文件名。
- `user_batch_queries/` 里有文件，但 `master.sh` 运行时没有同步到 scratch。
- 你选了 query，但没有选对应的 region，结果看起来空。
- query XML 格式不完整，ModelInterface 解析失败。
