[Home](Home)  
Step-1: [How to build GCAM on HPC](1-Build)  
Step-2: [How to run GCAM on HPC](2-Run)  
Step-3: [How to query GCAM output on HPC](3-Query)

这页只讲一件事：把 `gcam-hpc-PKU` 编到能生成 `gcam-core/exe/gcam.exe`。

# 1: Build GCAM

## 1.1 初始化仓库

先把仓库和子模块拉下来。

```sh
git clone https://github.com/jerrysong0128/gcam-hpc-PKU.git
cd gcam-hpc-PKU
git submodule update --init --recursive
```

如果 `gcam-core` 里还是缺 `hector` 或 `modelinterface`，再单独补一次：

```sh
cd gcam-core
make install_hector
git submodule update --init cvs/objects/climate/source/hector
git submodule update --init output/modelinterface/modelinterface
```

## 1.2 选对编译环境

这个仓库提供了两套编译环境配置。

WM1 用共享依赖，脚本是 `gcam-hpc-tools/build-tools/gcam-hpc-build-shared-libs-wm1.setup`。

WM2 用本地依赖，脚本是 `gcam-hpc-tools/build-tools/gcam-hpc-build-relative-libs-wm2.setup`。

WM1 和 WM2 的路径、module、partition 都不一样，不要混用。

仓库里当前能看到的依赖素材主要是：

- `gcam-hpc-tools/build-tools/archive/jars.zip`
- `gcam-hpc-tools/build-tools/lib/eigen-3.4.0`

但 WM2 的 setup 文件写的是 `build-tools/libs/...` 这一套路径。
如果你的本地目录还没有这些路径，就先把目录补齐，或者直接改 setup 文件里的路径，让它们和你实际放置的位置一致。

## 1.3 设置环境变量

编译前先设置工作区根目录，然后 source 对应 setup 文件。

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

如果你在 WM1 上使用仓库里的脚本，记得先把 `gcam-hpc-build-shared-libs-wm1.setup` 里的 `GCAM_HPC_PKU_HOME` 占位符改成你的绝对路径。

## 1.4 编译

进入 `gcam-core` 后先清理旧产物，再编译。

```sh
cd gcam-core
make clean
make gcam -j 8
```

`-j 8` 表示 8 个并行 jobs，不是 16 个。你可以按自己的 CPU 配额调成 `-j 16` 或其他合适的数。

## 1.5 成功标志

下面这些现象通常说明编译成功了：

- `gcam-core/exe/gcam.exe` 出现
- `make` 输出里有 `BUILD COMPLETED`
- `cvs/objects/build/linux` 下没有新的报错

## 1.6 常见问题

- `GCAM_WORKSPACE` 没设对，setup 文件找不到源码或库。
- `build-tools` 里的路径和 setup 文件不一致，尤其是 `jars`、`eigen`、`java_linux`、`tbb-linux`、`boost-lib`。
- 子模块没拉全，`hector` 或 `modelinterface` 缺文件。
- 用错了 WM1 / WM2 的 setup，导致 module、partition 或依赖路径不匹配。
