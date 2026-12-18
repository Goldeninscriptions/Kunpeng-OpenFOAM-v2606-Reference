# 赛题规则与提交边界

[回到首页](../README.md) · [矩阵文件索引](MATRICES.md)

本页依据赛事方《OpenFOAM 编译与提交指南》第 1、3–7 节和《选手手册》提交说明整理。正式参赛请以当期赛事方发布的原文为准。

## 1. 源码修改范围

| 对象 | 赛事边界 |
|---|---|
| 来源于 `$FOAM_SRC/OpenFOAM/matrices/` 的源文件 | 可在个人副本中优化实现，保留函数签名。按[索引](MATRICES.md)查 Linux 原路径 |
| `simpleFoam.C`、`UEqn.H`、`pEqn.H`、`createFields.H` | 保持原样。用于追踪方程的装配与求解顺序 |
| `src/finiteVolume/fvMatrices/`、`src/OpenFOAM/fields/`、`src/Pstream/` 及其他目录 | 只读。即使名称含 Matrix 或由矩阵代码调用，也不因此获得修改权限 |
| 第三方库、MPI 库、算例、网格和运行配置 | 保持原样。不能用减少步数、放宽容差、更换求解器配置等方式获取成绩 |
| 个人提交目录的 `Make/files` 和 `Make/options` | 按赛事指南接入矩阵源文件并设置应用输出与链接选项。该步骤不扩大算法源码的可修改范围 |

`$FOAM_SRC` 对应 OpenFOAM 根目录下的 `src`。仓库里为兼容文件系统而增加的 `template/` 和 `case-variant/` 目录不属于上游路径。复制到 Linux 时按 [source-index.tsv](source-index.tsv) 的 `upstream_path` 还原。

## 2. 运行与评价

鲲鹏是赛事名称。比赛使用灵晟超算平台，搭载自研 LX2 处理器。

| 项目 | 约束 |
|---|---|
| 程序与算例 | OpenFOAM v2606，`simpleFoam`，官方预处理的 DrivAer 21M 算例 |
| 运行资源 | 单节点 576 核，时限 30 分钟。手册自测样例申请 256G 内存 |
| 官方运行入口 | 使用算例自带的 `Allrun-solve`，沿用内置 MPI 启动和 HBM 绑定 |
| 完整性 | 必须跑到 `Time = 200`。逐步检查求解记录 |
| 正确性 | 每一步 p 的 `Final residual < 1e-8`，其余变量的 `Final residual < 1e-4`。两者均为严格小于 |
| 成绩 | 取最后一条 `ExecutionTime` 的秒数除以 200，单位为秒/步，越低越好 |
| 交付 | 源码包上限 30 MB，不含对象文件、静态库、动态库和可执行程序 |

排队时间、作业总墙钟时间、单个函数的累计耗时不能直接代入计分公式。

## 3. 从原版到提交副本

手册要求从原版 `simpleFoam` 拷贝个人应用目录，按需引入矩阵实现。仓库中的 [Make/files](../applications/solvers/incompressible/simpleFoam/Make/files) 和 [Make/options](../applications/solvers/incompressible/simpleFoam/Make/options) 均保留上游原文。以下示例只说明参赛副本怎样接入。

1. 先把目标源文件复制到 `simpleFoam-submission/matrices/`，保留 `matrices/` 以下的原始大小写和相对目录。
2. 在个人副本的 `Make/files` 中把需要独立编译的 `.C` 列在 `simpleFoam.C` 之前，输出到用户程序目录。例如只引入 `lduMatrixATmul.C` 时使用下列内容。

```text
matrices/lduMatrix/lduMatrix/lduMatrixATmul.C
simpleFoam.C

EXE = $(FOAM_USER_APPBIN)/simpleFoam
```

3. 保留原来的链接库，在个人副本的 `EXE_LIBS` 末尾追加 `-Wl,--export-dynamic`，确保上一行正确续行。检查实际执行的是自己的程序且目标函数被调用。头文件和经包含展开的模板实现要按实际依赖处理。
4. 在官方环境使用 `wclean` 和 `wmake`，通过官方算例自测。打包前清理编译产物，检查源码大小。

## 4. 提交结构

按手册第 7 节，页面上传 ZIP 包。外层为队伍 ID，包含清单和应用源码目录。下列为结构示意。

```text
<team-id>/
├── manifest.json
└── simpleFoam-submission/
    ├── README.md
    ├── simpleFoam.C
    ├── UEqn.H
    ├── pEqn.H
    ├── createFields.H
    ├── Make/
    │   ├── files
    │   └── options
    └── matrices/
        └── ... 按需引入的源码
```

`README.md` 说明改动的文件及思路。指南的清单示例采用 `spec_version` 为 `1.1`、`problem` 为 `openfoam`，并列出队伍 ID、提交时间、`Make/options` 和 HPCKit 26.1.RC1 / 毕昇编译器信息。选手手册说明同一题多次提交时以最后一次提交的成绩参与排名。

[首页](../README.md) · [查看版本与源码范围](SOURCES.md)
