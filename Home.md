# gcam-hpc-PKU Wiki

这个 wiki 只记录仓库里的实际操作流程。目标很明确：拿到 `gcam-hpc-PKU` 之后，按顺序完成编译、提交运行和结果查询。

这套说明对应 [GCAM](https://jgcri.github.io/gcam-doc/index.html) 在 PKU HPC 上的使用方式。

English: [Home-EN](Home-EN) | [Build-EN](1-Build-EN) | [Run-EN](2-Run-EN) | [Query-EN](3-Query-EN)

## 先看环境变量

- `GCAM_WORKSPACE` 用于编译，指向 `gcam-hpc-PKU` 仓库根目录。
- `GCAM_HPC_WORKSPACE` 用于运行，也指向同一个仓库根目录。

## 仓库中主要看这些目录

- `gcam-core`：GCAM core 的源码和编译产物。
- `gcam-hpc-tools/build-tools`：编译相关的 setup 文件、依赖压缩包和第三方库。
- `gcam-hpc-tools/run-tools`：提交运行、生成 permutation、收集 query 输出的脚本。
- `gcam-hpc-tools/configuration-sets`：默认配置文件和 batch XML 样例。
- `gcam-hpc-tools/query-tools`：query 生成器和用户 query XML。
- `gcam-scratch`：运行时自动创建的 scratch 目录，保存临时文件和输出。

## 阅读顺序

Step-1: [如何在 HPC 上编译 GCAM](1-Build)  
Step-2: [如何在 HPC 上运行 GCAM](2-Run)  
Step-3: [如何查询 GCAM 输出](3-Query)

## 使用前确认

这份 wiki 尽量按仓库当前脚本写。
如果你换了机器、集群或目录结构，先检查这些位置是否需要改成自己的路径或 partition：

- `gcam-hpc-tools/gcam_workspace.setup`
- `gcam-hpc-tools/build-tools/gcam-hpc-build-relative-libs-wm2.setup`
- `gcam-hpc-tools/build-tools/gcam-hpc-build-shared-libs-wm1.setup`
- `gcam-hpc-tools/master.sh`
- `gcam-hpc-tools/run-tools/run-template/gcam_template_WM1.slurm`
- `gcam-hpc-tools/run-tools/run-template/gcam_template_WM2.slurm`
