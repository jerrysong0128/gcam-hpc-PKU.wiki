[首页](Home) → [3. QUERY](3-Query) → Option 2: gcamreport · [English](gcamreport-EN)

# gcamreport：导出 IAMC CSV

本页是 **QUERY → Option 2: gcamreport** 的详细说明。默认
Option 1（GCAM QUERY）及两种方式的比较见 [QUERY 页面](3-Query)。

本页说明如何配置环境，并用 `run-pipeline.sh --postprocess gcamreport`
把每个情景的 GCAM 数据库转换成 IAMC CSV，最后由 shell 合并。
gcam-core 和 GCAM-China 使用同一个入口、同一个容器和同一份 `report-config.R`。
GCAM-China 8.2 的 SSP1 + SSP2 流程已在 PKU wm2 跑通。

**GCAM → BaseX 数据库 → 每个情景的 IAMC CSV → 合并 CSV**。

脚本根据模型目录名或数据库版本识别 GCAM-China，调用并列子模块
`gcamchina-report` 的 R 代码；core 则使用 gcamreport 包的对应版本映射。
当前 China 导出的是 `Region=China` 的全国汇总，省级计算在源码内部聚合。

## 1. 配置超算环境

先按[编译页面](1-Build)准备模型源码和 `exe/gcam.exe`。
模型与情景 XML 必须匹配。工作区需要 Bash、rsync、Perl、Slurm，以及
解压后的 GCAM 依赖。已有仓库先更新并初始化两个 reporting 子模块：

```bash
cd /absolute/path/to/gcam-hpc-PKU
git pull --ff-only
git submodule update --init --recursive
test -s gcam-hpc-tools/query-tools/gcamreport/DESCRIPTION
test -s gcam-hpc-tools/query-tools/gcamchina-report/Reporting.R
```

如果 `gcamchina-report/` 还是空目录，说明子模块未初始化。超算不能连接
GitHub 时，在可联网机器上初始化，再把完整源码传到超算对应目录。

依赖包首次使用时解压两次：

```bash
cd gcam-hpc-tools/build-tools
unzip gcam-hpc-pku-libs.zip
unzip archive/libs.zip
```

应得到 `libs/boost-lib`、`eigen`、`jars`、`java_linux` 和 `tbb-linux`。
宿主机 GCAM 使用这些依赖，reporting 还会读取 `libs/jars/`。
R、报告包和报告用的 Java 由 SIF 提供，宿主机无需另装 R。

在超算上设置路径并加载统一环境：

```bash
export GCAM_HPC_WORKSPACE=/absolute/path/to/gcam-hpc-PKU
export GCAM_HPC_CLUSTER=wm2
export GCAMDIR="$GCAM_HPC_WORKSPACE/gcam-china-dev"
source "$GCAM_HPC_WORKSPACE/gcam-hpc-tools/build-tools/environment.sh"
```

core 运行时把 `GCAMDIR` 改为实际的 core 源码目录。工作区存在多个模型时
必须显式选择。也可以把工作区和集群默认值保存在 `build-tools/environment.sh`。
wm2 profile 会加载 `gcc/12.2.0`，设置依赖和 Slurm 模板；模型编译在申请到的
计算节点完成。其他集群还需调整 profile、运行脚本中的编译器和库路径，以及
RUN 和合并作业的 Slurm partition。

| 变量 | 默认值或作用 |
| --- | --- |
| `GCAM_HPC_WORKSPACE` | 超算上的仓库绝对路径 |
| `GCAM_HPC_CLUSTER` | `wm2`；也可选择 `wm1` 或自定义 profile |
| `GCAMDIR` | 模型源码目录；显式 export 优先于自动识别 |
| `GCAMREPORT_SIF` | `$GCAM_HPC_WORKSPACE/containers/gcamreport/gcamreport.sif` |
| `GCAMREPORT_MODULE` | `singularity/3.11.3`；显式空值表示使用 PATH 中的 runtime |
| `GCAMREPORT_CONFIG` | `$TOOLDIR/query-tools/reporting/report-config.R` |
| `POSTPROCESS` | 默认 `query`；命令行 `--postprocess gcamreport` 选择本次 IAMC 输出 |
| `SCRATCHDIR` | 固定为 `$GCAM_HPC_WORKSPACE/gcam-scratch` |

需要覆盖时，在提交前 export。通常无需设置 `GCAMREPORT_MI_JAR`：脚本使用
SIF 内 rgcam 已编译的 ModelInterface JAR，并绑定宿主机依赖 JAR。
仅修改 shell 的 `CLASSPATH` 不会改变 rgcam 的连接配置。

## 2. 一次性准备或复用 SIF

超算已有可用的 `containers/gcamreport/gcamreport.sif` 时，直接复用。
China reporting 使用同一个 SIF，从子模块读取 R 源码，无需另建 China 容器。

首次构建在允许构建容器且可联网的 **Linux x86_64** 机器上完成，
需要 rsync、Apptainer/Singularity；默认 sandbox 下载还需 curl、jq、
sha256sum、stat 和 tar。原生 macOS/ARM 不能运行此准备脚本。

```bash
cd /absolute/path/to/gcam-hpc-PKU
git submodule update --init --recursive
export GCAMREPORT_MODULE=singularity/3.11.3  # PKU wm2；其他站点改为实际模块
bash gcam-hpc-tools/query-tools/reporting/prepare-container.sh
```

脚本优先使用可用的 Docker，否则构建用户拥有的 sandbox，无需 Docker、
sudo 或 fakeroot。它下载固定的 R/Java 基础镜像，在容器内安装兼容依赖
和仓库选定的 core gcamreport 包，通过验证后生成 `gcamreport.sif`。
依赖安装自动包含 dplyr 1.1.4；无需在宿主机单独执行 `install-dependencies.R`。
构建时的映射数据修正在源码副本中完成，两个子模块都保持原样。

准备时需要镜像仓库和 CRAN 网络，后续作业离线使用 SIF。在其他机器构建后，
将 SIF 传入超算并确认计算节点可读取；路径不同时 export `GCAMREPORT_SIF`。
源码、配置和 JAR 依赖也必须对计算节点可见。login 节点负责提交，模型、
报告和完整 R/Java 检查在 Slurm 作业内执行；构建也使用允许此工作负载的节点。

脚本拒绝覆盖已有 SIF。需要重建时换输出目录，再选择验证后的文件：

```bash
bash gcam-hpc-tools/query-tools/reporting/prepare-container.sh \
    /absolute/path/to/new-container-directory
export GCAMREPORT_SIF=/absolute/path/to/new-container-directory/gcamreport.sif
```

可选构建设置与镜像缓存见
[reporting README](https://github.com/jerrysong0128/gcam-hpc-PKU/blob/main/gcam-hpc-tools/query-tools/reporting/README.md)。

## 3. 配置地区、变量和年份

保留 `query-tools/reporting/report-config.R` 作为统一配置入口：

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

例如，`desired_variables = c("Population", "Emissions|CO2")` 选择变量，
`c("Emissions|CO2*")` 选择变量族；列出具体变量或模式并设置
`inverse_desired_variables = TRUE` 可排除这些变量。

core 可用 `desired_regions = c("China", "USA")` 选择地区，或用
`excluded_regions = c("USA")` 排除地区；地区选择也影响 World 汇总。
`ignore` 处理 core 的内部或政策市场名称。
China 在上游全国结果上应用地区、变量和 `final_year` 筛选，地区只有 `China`。
选择省名或 `USA` 不会生成新地区；其他 core 专用选项不改变 China 的计算。

保持最后三个参数为 `FALSE`。core 从 RData 导出 CSV，China 直接导出结果。
数据库、情景、映射和输出路径由任务传入。修改配置无需重建 SIF，也无需先
生成原生 QUERY XML。不同 batch 可以复制配置，并在提交前选择：

```bash
export GCAMREPORT_CONFIG=/absolute/path/to/my-report-config.R
```

提交前确定配置，运行期间不要修改。

## 4. 在 login 节点提交

加载环境后，检查路径和 runtime：

```bash
test -x "$GCAMDIR/exe/gcam.exe"
test -d "$TOOLDIR/build-tools/libs/jars"
test -r "$GCAMREPORT_SIF"
test -r "$GCAMREPORT_CONFIG"
source "$TOOLDIR/query-tools/reporting/container.sh"
report_prerequisites
```

完整 R/Java 和 BaseX `RunMIQuery` 检查由 RUN 作业执行。
模板中开启数据库输出，并放在每个情景的独立工作目录，例如：

```xml
<Value write-output="1" append-scenario-name="0" name="xmldb-location">./db/database_basexdb</Value>
```

脚本读取生成配置中的真实情景名和数据库路径。提交时指定匹配模型的 XML：

```bash
bash "$TOOLDIR/run-pipeline.sh" --postprocess gcamreport \
    /absolute/path/to/template.xml \
    /absolute/path/to/batch.xml
```

依次输入 `y` → `y` → 情景数量 → `y`。输入 `N` 只运行编号 `0` 到 `N-1`
的情景，并非让后续情景自动排队。两情景 batch 输入 `2`。
不传 XML 参数时使用仓库的 core 8.2 示例；China 必须显式传入自己的配置。

### 已跑通的 China SSP1 + SSP2 四行备忘录

现有工作区的 `configuration-sets/config/events/1013/record_1013_china.setup`
只保留以下四行入口：

```bash
export GCAMDIR=/lustre/home/2501112459/Desktop/GCAM_Workspace/gcam-hpc-PKU/gcam-china-dev
/lustre/home/2501112459/Desktop/GCAM_Workspace/gcam-hpc-PKU/gcam-hpc-tools/run-pipeline.sh --postprocess gcamreport \
    /lustre/home/2501112459/Desktop/GCAM_Workspace/gcam-hpc-PKU/gcam-hpc-tools/configuration-sets/config/events/1013/v82_china_default_template.xml \
    /lustre/home/2501112459/Desktop/GCAM_Workspace/gcam-hpc-PKU/gcam-hpc-tools/configuration-sets/config/events/1013/batch_china_ssp1_ssp2_1013.xml
```

模板来自 China 模型的 default configuration，batch 生成
`GCAM_China_SSP1` 和 `GCAM_China_SSP2`。该 memo 和 XML 是现有工作区的本地
文件，`events/` 被 Git 忽略，新 clone 不包含它们；在已准备的工作区复用，
或换成自己的模型匹配文件。配置好上述环境默认值后，memo 不需要再加其他行。

每次输入同步都使用原有 `gcam-scratch/input`，只给输出创建时间戳目录。
同一工作区同时只运行一套 pipeline。提交后 Ctrl-C 只结束队列显示，
已提交作业继续运行。

## 5. 查看 CSV、模型状态和日志

```text
gcam-scratch/output/run_<timestamp>/
├── jobs.env
├── output_<index>.txt
├── model_status_<index>.txt
├── out_iamc_<index>/
│   ├── report.log
│   └── iamc.csv
└── IAMC_Final_<merge-jobid>.csv
```

表头为 `Model,Scenario,Region,Variable,Unit,<years>`。
合并作业依赖 RUN 成功，检查 CSV 表头一致，在 shell 中保留一次表头并拼接行。
core 和 China 共用这个合并过程。Slurm 日志在
`gcam-runjob-log/gcamRunjob.<RUN_JOB_ID>.out` 和
`gcam-runjob-log/gcamCatCSV.<MERGE_JOB_ID>.out`。

已验证的 China batch 每个情景 117 个变量，合并后 234 行；年份有 20 列，
从 2005 到 2100，包含模型实际的 2021 校准年。部分容量及新增容量计算的
非有限值导出为空白，表示缺失；该 batch 的变量数量不保证适用于所有数据库。

合并成功后通常清理 `gcam-scratch/exe_*` 和 `configuration-sets/temp` 中的
生成配置，保留 input 和输出。需要保留数据库以便检查或重新导出时，提交前
`export GCAM_KEEP_SCRATCH=1`；恢复默认清理用 `unset GCAM_KEEP_SCRATCH`。

模型收敛与报告成功分别记录。GCAM 返回 `1`，但同时有完成标记和明确的
未收敛期汇总时，仍可导出已完成数据库；原始状态保存在
`model_status_<index>.txt`。使用结果前检查该文件和模型日志。
崩溃或未完成运行会阻止报告。

## 6. 常见问题

| 问题 | 处理 |
| --- | --- |
| China 子模块为空 | 在仓库根目录执行 `git submodule update --init --recursive` |
| SIF、模块或配置路径不存在 | 核对环境变量、依赖解压目录及计算节点可见性 |
| `RunMIQuery` 找不到 | 检查宿主机 JAR 目录和自定义 `GCAMREPORT_MI_JAR`；通常使用 SIF 内默认 JAR |
| core 映射版本不支持 | 核对 Slurm preflight 打印的镜像映射，使用与模型匹配的版本 |
| CSV 表头不同 | 同一 batch 使用一致配置和年份列，再重新导出、合并 |
| RUN 期间 merge 显示 `Dependency` | 等待 RUN 完成 |
| RUN 失败后 merge 显示 `DependencyNeverSatisfied` | 先查看 RUN 日志和 `out_iamc_<index>/report.log` 的首个错误 |

原生 QUERY 仍使用 `--postprocess query` 和独立的 XML 配置，见[查询页面](3-Query)。
