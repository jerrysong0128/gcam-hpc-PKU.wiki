[Home](Home)  
Step-1: [编译](1-Build) · Step-2: [运行](2-Run) · Step-3: [查询](3-Query)

English: [Build-EN](1-Build-EN)

# 1. 编译 GCAM

## 1.1 初始化仓库并下载源码

首次 clone 时初始化子模块：

```bash
git clone --recurse-submodules https://github.com/jerrysong0128/gcam-hpc-PKU.git
cd gcam-hpc-PKU
```

已有 checkout 更新后执行 `git submodule update --init --recursive`。
`query-tools/gcamreport` 和 `query-tools/gcamchina-report` 都应有源码。

超算登录节点访问 GitHub 可能不稳定。请先在本地浏览器下载所需版本：

- [gcam-core releases](https://github.com/JGCRI/gcam-core/releases)
- [gcam-china releases](https://github.com/umd-cgs/gcam-china/releases)

将压缩包上传到 `gcam-hpc-PKU/` 根目录并解压。源码目录必须包含：

```text
cvs/objects/build/linux
```

`gcam-core/`、`gcam-core-v8.2/`、`gcam-china-v8/` 和 `gcam-china-dev/`
这类目录都可以被自动识别。工作区中如果有多个匹配目录，请在加载环境前
显式设置 `GCAMDIR`。

## 1.2 解压 HPC 依赖

依赖包需要解压两次：

```sh
cd gcam-hpc-tools/build-tools
unzip gcam-hpc-pku-libs.zip
unzip archive/libs.zip
```

完成后应得到：

```text
libs/
├── boost-lib/
├── eigen/
├── jars/
├── java_linux/
└── tbb-linux/
```

检查目录：

```sh
test -d libs/boost-lib &&
test -d libs/eigen &&
test -d libs/jars &&
test -d libs/java_linux &&
test -d libs/tbb-linux
```

## 1.3 配置统一环境

编辑：

```text
gcam-hpc-tools/build-tools/environment.sh
```

至少确认：

```sh
export GCAM_HPC_WORKSPACE=/absolute/path/to/gcam-hpc-PKU
export GCAM_HPC_CLUSTER=wm2   # wm1、wm2，或自定义 profile
export GCAMDIR="$GCAM_HPC_WORKSPACE/gcam-china-dev"  # 或实际的 core 目录
```

加载环境：

```sh
source "$GCAM_HPC_WORKSPACE/gcam-hpc-tools/build-tools/environment.sh"
```

如需适配其他集群，复制 `build-tools/profiles/custom.profile` 为
`<cluster>.profile`，填写 module、依赖路径和 Slurm 模板。

## 1.4 编译

```sh
cd "$GCAM_LIB"
make clean
make gcam -j 16
```

编译在申请到的计算节点完成。`GCAM_LIB` 指向所选源码的
`cvs/objects/build/linux`，并行数按分配的 CPU 调整。

编译完成后，按 [RUN 页面](2-Run)提交任务；提交前先配置
[QUERY 的 Option 1（默认）或 Option 2（gcamreport）](3-Query)。

## 1.5 检查

- 编译命令退出码为 0。
- 源码目录的 `exe/gcam.exe` 可执行文件已经生成。
- `GCAMDIR`、`GCAM_LIB` 和 `TOOLDIR` 指向预期位置。
- 若提示缺少 Boost、Eigen、TBB、Java 或 JAR，先检查
  `build-tools/libs/` 是否完整，再检查所选 cluster profile。
