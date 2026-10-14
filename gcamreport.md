[首页](Home) → [3. QUERY](3-Query) → Option 2: gcamreport · [English](gcamreport-EN)

# gcamreport：导出 IAMC CSV

本页说明 QUERY Option 2 所需的 SIF、报告配置和 IAMC 输出。
模型编译与统一环境见 [BUILD](1-Build)，通用提交与作业管理见 [RUN](2-Run)。

## 1. 准备或复用 SIF

默认文件为 `containers/gcamreport/gcamreport.sif`，已有可用文件时直接复用。
gcam-core 和 GCAM-China 共用这个 SIF。它包含 R、Java 和 reporting 依赖，
宿主机无需另装 R。

### 首次构建

在允许构建容器、可访问镜像仓库和 CRAN 的 **Linux x86_64** 机器上运行。
需要 rsync、Apptainer/Singularity，以及默认下载器使用的 curl、jq、
sha256sum、stat 和 tar。原生 macOS/ARM 不适用。

```bash
cd /absolute/path/to/gcam-hpc-PKU
git submodule update --init --recursive
export GCAMREPORT_MODULE=singularity/3.11.3  # PKU wm2；其他站点使用实际模块
bash gcam-hpc-tools/query-tools/reporting/prepare-container.sh
```

脚本自动选择可用的 Docker 或 sandbox，安装并验证依赖后生成 SIF。
构建需要网络，后续计算作业可离线使用。若在其他机器构建，将文件传到
超算的默认位置，并确保计算节点可读取。

### 使用其他 SIF 或重建

自定义路径必须是计算节点可读取的绝对路径，提交前设置：

```bash
export GCAMREPORT_SIF=/absolute/path/to/gcamreport.sif
```

脚本不会覆盖已有 SIF。需要重建时指定另一个输出目录：

```bash
bash gcam-hpc-tools/query-tools/reporting/prepare-container.sh \
    /absolute/path/to/new-container-directory
export GCAMREPORT_SIF=/absolute/path/to/new-container-directory/gcamreport.sif
```

超算运行时默认加载 `singularity/3.11.3`，由 `GCAMREPORT_MODULE` 控制。
其他站点改为实际模块；已通过 PATH 提供 runtime 时可设置
`export GCAMREPORT_MODULE=""`。镜像来源、缓存和可选构建参数见
[reporting README 的 SIF 章节](https://github.com/jerrysong0128/gcam-hpc-PKU/blob/main/gcam-hpc-tools/query-tools/reporting/README.md#2-prepare-or-reuse-the-reporting-container)。

## 2. 配置报告

编辑 `gcam-hpc-tools/query-tools/reporting/report-config.R`。默认配置为：

```r
report_options <- list(
  final_year = 2100,
  desired_regions = "All",
  excluded_regions = character(),
  desired_variables = "All",
  inverse_desired_variables = FALSE,
  ignore = c("scrap-constraint", "CO2_NearTerm", "globalCO2_LTG"),
  save_output = FALSE,
  launch_ui = FALSE,
  interactive = FALSE
)
```

`desired_variables = c("Population", "Emissions|CO2")` 选择具体变量，
`c("Emissions|CO2*")` 选择变量族；设置 `inverse_desired_variables = TRUE`
可排除列出的变量。`final_year` 控制最后输出年份。

core 可通过 `desired_regions` 和 `excluded_regions` 筛选地区，所选地区也
影响 World 汇总。China 当前只导出全国 `China`，可筛选变量和年份；
地区范围与源码说明见 [GCAM-China reporting](gcamchina-report)。

批处理保持 `save_output`、`launch_ui`、`interactive` 为 `FALSE`。
修改报告配置无需重建 SIF。需要独立配置时，复制该 R 文件并在提交前设置：

```bash
export GCAMREPORT_CONFIG=/absolute/path/to/my-report-config.R
```

同一 batch 使用一致配置，运行期间不要修改。

## 3. 提交 IAMC 导出任务

在已加载统一环境的登录节点，先检查 SIF、runtime 和报告依赖：

```bash
source "$TOOLDIR/query-tools/reporting/container.sh"
report_prerequisites
```

完整 R/Java 和 BaseX 检查由 Slurm 作业自动执行。
情景模板需开启数据库输出，例如：

```xml
<Value write-output="1" append-scenario-name="0" name="xmldb-location">./db/database_basexdb</Value>
```

使用与模型匹配的 template 和 batch，在 RUN 入口加 `--postprocess gcamreport`：

```bash
bash "$TOOLDIR/run-pipeline.sh" --postprocess gcamreport \
    /absolute/path/to/template.xml \
    /absolute/path/to/batch.xml
```

交互提示、情景数量和通用运行规则见 [RUN](2-Run#24-启动-pipeline)。

<details>
<summary>已验证的 China SSP1 + SSP2 四行示例</summary>

现有工作区的 `configuration-sets/config/events/1013/record_1013_china.setup`：

```bash
export GCAMDIR=/lustre/home/2501112459/Desktop/GCAM_Workspace/gcam-hpc-PKU/gcam-china-dev
/lustre/home/2501112459/Desktop/GCAM_Workspace/gcam-hpc-PKU/gcam-hpc-tools/run-pipeline.sh --postprocess gcamreport \
    /lustre/home/2501112459/Desktop/GCAM_Workspace/gcam-hpc-PKU/gcam-hpc-tools/configuration-sets/config/events/1013/v82_china_default_template.xml \
    /lustre/home/2501112459/Desktop/GCAM_Workspace/gcam-hpc-PKU/gcam-hpc-tools/configuration-sets/config/events/1013/batch_china_ssp1_ssp2_1013.xml
```

模板来自 China 的 default configuration，batch 包含 `GCAM_China_SSP1`
和 `GCAM_China_SSP2`。memo 与 XML 位于 Git 忽略的 `events/`，新 clone
不包含这些文件；可在已准备的工作区复用，或换成自己的文件。

该案例每个情景有 117 个变量，合并后 234 行；20 个年份列从 2005 到 2100，
包含 2021 校准年。该数量仅适用于此案例。

</details>

## 4. 查看 IAMC CSV

```text
gcam-scratch/output/run_<timestamp>/
├── out_iamc_<index>/
│   ├── report.log
│   └── iamc.csv
└── IAMC_Final_<merge-jobid>.csv
```

表头为 `Model,Scenario,Region,Variable,Unit,<years>`。shell 合并作业检查
表头一致，保留一次表头并拼接各情景的行。China 部分容量计算的非有限值
以空白单元格表示。

作业日志、模型收敛检查及数据库保留方式见 [RUN 的状态与结果](2-Run#26-查看状态和结果)。

## 5. 常见问题

| 问题 | 处理 |
| --- | --- |
| SIF 或 runtime 不可用 | 核对 `GCAMREPORT_SIF` 的绝对路径、计算节点可见性及 `GCAMREPORT_MODULE` |
| China 子模块为空 | 按 [BUILD](1-Build#11-初始化仓库并下载源码) 初始化子模块 |
| `RunMIQuery` 找不到 | 检查 `build-tools/libs/jars/` 与自定义 `GCAMREPORT_MI_JAR`；通常使用 SIF 内默认 JAR |
| core 映射版本不支持 | 核对 Slurm preflight 打印的映射版本，选择匹配的 SIF |
| CSV 表头不同 | 同一 batch 使用一致配置和年份列，再导出合并 |
| reporting 失败 | 从 `out_iamc_<index>/report.log` 的首个错误开始排查 |
