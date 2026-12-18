# 鲲鹏 HPC 赛题 · OpenFOAM v2606 源码参考

本仓库收录鲲鹏 HPC 赛题 DrivAer 21M 算例相关的 OpenFOAM v2606 原版源码。所有上游文件保留原始内容，赛事规则摘要与文件索引位于 `docs/`。

## 源码与赛事说明

| 内容 | 位置 |
|---|---|
| 标准求解器和上游构建文件 | [simpleFoam](applications/solvers/incompressible/simpleFoam/) |
| 完整矩阵目录 | [matrices](src/OpenFOAM/matrices/) · [逐文件索引](docs/MATRICES.md) |
| 相关 OpenFOAM 库源码 | [src](src/) |
| 修改范围、计分规则与提交要求 | [赛事说明](docs/CONTEST.md) |
| 上游版本、路径映射和校验方法 | [来源说明](docs/SOURCES.md) · [文件清单](docs/source-index.tsv) |

**修改范围以 Linux 上游原始路径为准。** 赛题允许优化 `$FOAM_SRC/OpenFOAM/matrices/` 下的源文件，须保留函数签名。其他目录的源码仅供查阅。

## 使用范围

本仓库仅收录部分源码，缺少完整构建依赖、算例网格和运行字典，无法独立编译或直接作为参赛包提交。

上游版本为 [OpenFOAM v2606](https://gitlab.com/openfoam/core/openfoam/-/tree/481094fdf34f11ed6d0d603ee59a858a0124236d)，上游源码采用 [GPL-3.0-or-later](LICENSE.md)。参阅 [CITATION.cff](CITATION.cff) 与 [贡献者名单](CONTRIBUTORS.md)。本仓库为独立整理的学习资料，与主办方及上游项目无隶属关系。
