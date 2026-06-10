[Home](Home)  
Step-1: [如何在 HPC 上编译 GCAM](1-Build)  
Step-2: [如何在 HPC 上运行 GCAM](2-Run)  
Step-3: [如何查询 GCAM 输出](3-Query)

English: [Home-EN](Home-EN) | [Build-EN](1-Build-EN) | [Run-EN](2-Run-EN) | [Query-EN](3-Query-EN)

本页说明如何把 `gcam-hpc-PKU` 编译到生成 `gcam-core/exe/gcam.exe`。

# 1. 编译 GCAM

## 1.1 初始化仓库

先把仓库和子模块拉下来。

```sh
git clone https://github.com/jerrysong0128/gcam-hpc-PKU.git
cd gcam-hpc-PKU
git submodule update --init --recursive
```

如果 `gcam-core` 里仍然缺 `hector` 或 `modelinterface`，再补一次：

```sh
cd gcam-core
make install_hector
git submodule update --init cvs/objects/climate/source/hector
git submodule update --init output/modelinterface/modelinterface
```

## 1.2 选择编译环境

仓库提供两套编译配置。

- WM1 使用共享依赖，对应 `gcam-hpc-tools/build-tools/gcam-hpc-build-shared-libs-wm1.setup`
- WM2 使用本地依赖，对应 `gcam-hpc-tools/build-tools/gcam-hpc-build-relative-libs-wm2.setup`

两套配置的路径、module 和 partition 不同，不要混用。

当前仓库里能直接看到的依赖素材主要是：

- `gcam-hpc-tools/build-tools/archive/jars.zip`
- `gcam-hpc-tools/build-tools/lib/eigen-3.4.0`

如果 setup 文件里的路径和你的本地目录不一致，就按实际位置修改，不要依赖默认占位路径。

## 1.3 设置环境变量

编译前先设置工作区根目录，再加载对应的 setup 文件。

WM2 示例：

```sh
export GCAM_WORKSPACE=/path/to/gcam-hpc-PKU
source gcam-hpc-tools/build-tools/gcam-hpc-build-relative-libs-wm2.setup
```

WM1 示例：

```sh
export GCAM_HPC_PKU_HOME=/path/to/gcam-hpc-PKU
source gcam-hpc-tools/build-tools/gcam-hpc-build-shared-libs-wm1.setup
```

如果使用仓库里的 WM1 脚本，先把 `gcam-hpc-build-shared-libs-wm1.setup` 中的 `GCAM_HPC_PKU_HOME` 改成你的绝对路径。

## 1.4 执行编译

进入 `gcam-core` 后先清理旧产物，再执行编译。

```sh
cd gcam-core
make clean
make gcam -j 8
```

`-j 8` 表示 8 个并行任务。可以根据自己的 CPU 配额调整。

## 1.5 成功标志

通常出现以下结果，就可以认为编译完成：

- `gcam-core/exe/gcam.exe` 生成
- `make` 输出中出现 `BUILD COMPLETED`
- `cvs/objects/build/linux` 下没有新的错误

## 1.6 常见问题

- `GCAM_WORKSPACE` 没设对，setup 文件找不到源码或库。
- `build-tools` 里的路径和 setup 文件不一致，尤其是 `jars`、`eigen`、`java_linux`、`tbb-linux`、`boost-lib`。
- 子模块没有拉全，`hector` 或 `modelinterface` 缺文件。
- 混用了 WM1 和 WM2 的 setup，导致 module、partition 或依赖路径不匹配。
