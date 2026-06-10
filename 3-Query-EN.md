[Home-EN](Home-EN)  
Step-1: [How to build GCAM on HPC](1-Build-EN)  
Step-2: [How to run GCAM on HPC](2-Run-EN)  
Step-3: [How to query GCAM output on HPC](3-Query-EN)

中文: [Home](Home) | [编译](1-Build) | [运行](2-Run) | [查询](3-Query)

This page explains how to generate query XML and collect the results as CSV after the run finishes.

# 3. Query GCAM Output

<img src="images/GCAM-PKU-HPC-Query.drawio.png" alt="GCAM-PKU-HPC-Query Diagram" width="800">

## 3.1 What this step does

After GCAM finishes, `run_model.sh` calls ModelInterface and exports database content to CSV through the query XML.
So the query stage has only two tasks:

1. Generate the query XML you want
2. Point `xmldb_batch.xml` at that file

## 3.2 Generate user batch queries

<img src="images/create_batch_query_generator.png" alt="GCAM-PKU-HPC-Query Generator" width="800">

The repository provides two entry points:

- `gcam-hpc-tools/query-tools/batch_query_generator/create_batch_query_generator.ipynb`
- `gcam-hpc-tools/query-tools/batch_query_generator/create_batch_query_tools.py`

Both do the same thing: generate `output_queries_<timestamp>.xml` from the query definitions and the region list.

A typical workflow is:

1. Pick query definitions from `gcam-hpc-tools/query-tools/batch_query_generator/queries_xml/`
2. Read the region list from `gcam-hpc-tools/run-tools/SPA_mapping/SPA_mapping.csv`
3. Choose queries and regions in the notebook
4. Write the result to `gcam-hpc-tools/query-tools/user_batch_queries/`

`create_batch_query_tools.py` already includes these key functions:

- `read_regions_from_csv(...)`
- `build_query_xml(...)`
- `select_queries_and_regions(...)`

If you only need a quick query change, edit the corresponding `<supplyDemandQuery>` entries in `queries_xml/Main_queries.xml` or `queries_xml/shrwt_query.xml`.

## 3.3 Connect the query file to the run flow

`run-tools/run_model.sh` syncs `query-tools/user_batch_queries/` to `output/xmldb_queries/` in scratch.
That means the `<queryFile>` entry in `xmldb_batch.xml` must point to a file in that directory.

Example:

```xml
<queryFile>../output/xmldb_queries/output_queries_20251017_140554.xml</queryFile>
```

If you generate a new XML file, you can either:

1. Update `<queryFile>` to the new timestamped filename
2. Rename the file to a fixed name such as `output_queries_all.xml`

The file `gcam-hpc-tools/query-tools/user_batch_queries/xmldb_batch.xml` is a working example. Replace the filename with your own.

## 3.4 Download the results

`run_model.sh` writes CSV files to each task's `inter_query/` directory, and `cat_queries.sh` merges them into one final file.

The final output usually lives in:

- `gcam-scratch/output/run_YYYYmmdd_HHMMSS/out_query_<task>/`
- `gcam-scratch/output/run_YYYYmmdd_HHMMSS/Final_<jobid>.csv`

If you only need one task's results, open the matching `out_query_<task>` directory.

## 3.5 Common issues

- `xmldb_batch.xml` still points to an old query filename.
- `user_batch_queries/` contains files, but `master.sh` did not sync them to scratch.
- A query was selected, but the matching region was not selected, so the result looks empty.
- The query XML is incomplete and ModelInterface fails to parse it.
