[Home-EN](Home-EN)  
Step-1: [Build](1-Build-EN) · Step-2: [Run](2-Run-EN) · Step-3: [Query](3-Query-EN)

中文: [查询](3-Query)

# 3. QUERY: query output and merge

<img src="images/gcam-hpc-tutorial-Run-query.png" alt="GCAM-HPC QUERY output and merge" width="1000">

QUERY is the third stage of BUILD → RUN → QUERY: extract CSVs from the
scenario databases and merge the results. Both gcam-core and GCAM-China
support the two options below. Configure your choice before submitting RUN;
the pipeline executes it automatically after each model scenario.

| Option | RUN argument | Merged result |
| --- | --- | --- |
| [Option 1: GCAM QUERY (default)](#option-1-gcam-query-default) | Omit `--postprocess`, or use `--postprocess query` | `Final_<merge-jobid>.csv` |
| [Option 2: gcamreport](#option-2-gcamreport) | `--postprocess gcamreport` | `IAMC_Final_<merge-jobid>.csv` |

## Option 1: GCAM QUERY (default)

Use ModelInterface and a prepared QUERY XML to query each database. Follow
the configuration steps below.

### Prepare QUERY before RUN

For this option, before starting `run-pipeline.sh`:

1. Select queries and regions and generate the QUERY XML.
2. Point `modelinterface-batch.xml` to that XML.

The pipeline synchronizes this prepared set into scratch. After `gcam.exe`
returns for each scenario, `run-scenario.sh` executes ModelInterface and writes
that scenario's CSV output.

### Generate the QUERY XML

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

### Configure ModelInterface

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

### Automatic execution and merge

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

### Common issues

- `modelinterface-batch.xml` still points to an old timestamp.
- QUERY XML was generated but `<queryFile>` was not updated before RUN.
- A query or region name does not match the definition files.
- `build-tools/libs/jars/` was not extracted correctly, leaving an incomplete
  ModelInterface classpath.
- GCAM did not produce a queryable XMLDB.

## Option 2: gcamreport

Use `run-pipeline.sh --postprocess gcamreport` to export IAMC CSV directly
from the databases, without Option 1's QUERY XML. gcam-core and GCAM-China
share the reporting SIF, `report-config.R` and shell CSV merge. China
automatically uses its reporting submodule's R code.

See the [dedicated Option 2 guide: gcamreport → IAMC CSV](gcamreport-EN)
for environment configuration, container preparation, variable selection
and full submission commands.
