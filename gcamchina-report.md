[首页](Home) → [QUERY](3-Query) → [gcamreport](gcamreport)

# GCAM-China reporting 源码说明

源码是并列子模块 `gcam-hpc-tools/query-tools/gcamchina-report`，上游为
[rongqizhu/GCAM-China-reporting](https://github.com/rongqizhu/GCAM-China-reporting)。
China 自动调用该子模块的 R 代码，适配代码位于外层 `reporting/`。

上游最终导出全国 `China` 结果，省级计算在内部聚合。当前 wrapper 保留
数据库实际年份，并把部分容量计算的非有限值写为空白 CSV 单元格。
源码细节见 [reporting/gcamchina-report.md](https://github.com/jerrysong0128/gcam-hpc-PKU/blob/main/gcam-hpc-tools/query-tools/reporting/gcamchina-report.md)。

SIF、报告配置和运行示例统一见 [gcamreport](gcamreport)。
