# gcam-hpc-PKU Wiki

这个 wiki 只做一件事：把 `gcam-hpc-PKU` 仓库的实际操作流程写清楚，让别人拿到仓库后可以按步骤完成：

1. 编译 GCAM
2. 在 PKU HPC 上提交运行
3. 生成并查询输出结果

这套流程面向 [GCAM](https://jgcri.github.io/gcam-doc/index.html) 在 PKU HPC 上的使用场景。

## 你需要先知道的两个环境变量

- `GCAM_WORKSPACE`：编译时使用，指向 `gcam-hpc-PKU` 仓库根目录。
- `GCAM_HPC_WORKSPACE`：运行时使用，指向同一个仓库根目录。

## 仓库里主要看这些目录

- `gcam-core`：GCAM core，编译对象在这里。
- `gcam-hpc-tools/build-tools`：编译相关的 setup 文件、依赖压缩包和第三方库。
- `gcam-hpc-tools/run-tools`：提交运行、生成 permutation、收集 query 输出的脚本。
- `gcam-hpc-tools/configuration-sets`：默认配置文件和 batch XML 样例。
- `gcam-hpc-tools/query-tools`：query 生成器和用户 query XML。
- `gcam-scratch`：运行时自动创建的 scratch 目录，存放每次运行的临时文件和输出。

## 推荐阅读顺序

Step-1: [How to build GCAM on HPC](1-Build)  
Step-2: [How to run GCAM on HPC](2-Run)  
Step-3: [How to query GCAM output on HPC](3-Query)

## 先看这个

这份 wiki 会尽量贴着仓库当前脚本写。
如果你在别的机器或别的集群上使用，优先检查这些地方是否需要改成你自己的路径或 partition：

- `gcam-hpc-tools/gcam_workspace.setup`
- `gcam-hpc-tools/build-tools/gcam-hpc-build-relative-libs-wm2.setup`
- `gcam-hpc-tools/build-tools/gcam-hpc-build-shared-libs-wm1.setup`
- `gcam-hpc-tools/master.sh`
- `gcam-hpc-tools/run-tools/run-template/gcam_template_WM1.slurm`
- `gcam-hpc-tools/run-tools/run-template/gcam_template_WM2.slurm`
