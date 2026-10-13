[首页](Home) · [gcamreport：IAMC CSV 与环境配置](gcamreport)

# GCAM-China reporting 源码说明

China reporting 已接入同一套 IAMC 流程。环境、容器准备、R 配置、四行
SSP1 + SSP2 入口和 CSV 结果说明集中在 [gcamreport 页面](gcamreport)。
使用 `--postprocess gcamreport`，脚本自动选择 China 源码；容器、配置和
shell CSV 合并过程与 core 共用。

源码是并列子模块 `gcam-hpc-tools/query-tools/gcamchina-report`，上游为
[rongqizhu/GCAM-China-reporting](https://github.com/rongqizhu/GCAM-China-reporting)。
在仓库根目录执行 `git submodule update --init --recursive` 后才能使用。
所有适配代码放在外层 `reporting/`，不修改子模块。

上游最终导出的是全国 `China` 结果，省级计算在内部聚合。
当前 wrapper 保留数据库实际年份，并把容量计算的非有限值写为空白 CSV 单元格。
更多源码说明见 [reporting/gcamchina-report.md](https://github.com/jerrysong0128/gcam-hpc-PKU/blob/main/gcam-hpc-tools/query-tools/reporting/gcamchina-report.md)。
