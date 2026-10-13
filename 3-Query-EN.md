[Home-EN](Home-EN)  
Step-1: [Build](1-Build-EN) · Step-2: [Run](2-Run-EN) · Step-3: [Query](3-Query-EN)

中文: [查询](3-Query)

# 3. Configure and Execute QUERY

<img src="images/gcam-hpc-tutorial-Run-query.png" alt="GCAM-HPC QUERY output and merge" width="1000">

This page applies to native `--postprocess query`. For gcam-core or
GCAM-China IAMC CSV, [`--postprocess gcamreport`](gcamreport-EN) uses the shared
container and R config, without the QUERY XML generation below.

## 3.1 QUERY must be prepared before RUN

QUERY is not selected after the run. Before starting `run-pipeline.sh`:

1. Select queries and regions and generate the QUERY XML.
2. Point `modelinterface-batch.xml` to that XML.

The pipeline synchronizes this prepared set into scratch. After `gcam.exe`
returns for each scenario, `run-scenario.sh` executes ModelInterface and writes
that scenario's CSV output.

## 3.2 Generate the QUERY XML

Edit:

```text
gcam-hpc-tools/query-tools/batch_query_generator/query-config.yaml
```

Set `selected_regions` and `selected_queries`, then run:

```sh
cd "$TOOLDIR/query-tools/batch_query_generator"
python3 build_queries.py query-config.yaml
```

The query definitions come from:

```text
query-definitions/main-queries.xml
query-definitions/share-weight-query.xml
```

The default output is:

```text
query-tools/user_batch_queries/queries-YYYYmmdd-HHMMSS.xml
```

`interactive-query-builder.ipynb` is also available. The Python CLI, regular
widget and checkbox widget all use the same `user_batch_queries/` output
directory.

Generated `queries-*.xml` files are local user configuration and are ignored
by Git.

## 3.3 Configure ModelInterface

Edit:

```text
gcam-hpc-tools/query-tools/user_batch_queries/modelinterface-batch.xml
```

Point `<queryFile>` to the generated file, for example:

```xml
<queryFile>../output/xmldb_queries/queries-20260726-110822.xml</queryFile>
```

This is the relative path after synchronization into scratch. Confirm that the
filename matches exactly before submitting RUN.

## 3.4 Automatic execution and merge

`run-pipeline.sh` synchronizes `user_batch_queries/` into:

```text
gcam-scratch/output/xmldb_queries/
```

Each scenario writes CSV files under `exe_N/inter_query/`. After a successful
RUN, `merge-query-results.sh` copies them to:

```text
gcam-scratch/output/run_YYYYmmdd_HHMMSS/out_query_N/
```

and merges them into:

```text
Final_<merge-jobid>.csv
```

## 3.5 Common issues

- `modelinterface-batch.xml` still points to an old timestamp.
- QUERY XML was generated but `<queryFile>` was not updated before RUN.
- A query or region name does not match the definition files.
- `build-tools/libs/jars/` was not extracted correctly, leaving an incomplete
  ModelInterface classpath.
- GCAM did not produce a queryable XMLDB.
