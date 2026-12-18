# 上游版本、路径映射与校验

[首页](../README.md) · [矩阵文件索引](MATRICES.md) · [逐文件来源](source-index.tsv)

## 来源

本仓库从 OpenFOAM v2606 发布源码中选取与 `simpleFoam` 相关的文件。版本信息来自发行包的 `META-INFO/manifest.txt` 和 [CITATION.cff](../CITATION.cff)。这里的上游版本号与本参考仓库自己的 Git 提交号是两套标识。

| 标识 | 值 |
|---|---|
| 上游代码 | [OpenFOAM / core / openfoam](https://gitlab.com/openfoam/core/openfoam) |
| 版本 | v2606，API 2606，patch 0 |
| 上游提交 | [481094fdf34f11ed6d0d603ee59a858a0124236d](https://gitlab.com/openfoam/core/openfoam/-/tree/481094fdf34f11ed6d0d603ee59a858a0124236d) |
| 上游构建标识 | `_481094fdf3-20260618` |
| 上游许可与署名 | [GPL-3.0-or-later](../LICENSE.md) · [CONTRIBUTORS.md](../CONTRIBUTORS.md) |

对收录的每个上游文件都按原始字节计算 Git blob ID，与本地发行包清单逐一比对。735 项均匹配。这个检查可以排除本机编译时对所选文件的内容改动。它不能证明其他平台的所有安装文件与发行包完全一致。

## 收录边界

- **标准求解器**共 6 个文件，位于 [simpleFoam](../applications/solvers/incompressible/simpleFoam/)。包含主程序、三个直接相关的头文件和两份上游 Make 文件。没有带入其它派生求解器。
- **完整矩阵目录**共 212 个文件，位于 [matrices](../src/OpenFOAM/matrices/)。覆盖上游清单中的该子树，保留头文件、实现和原有说明。
- **上下游参考**共 514 个文件，包括有限体积方程、SIMPLE 控制、湍流模型、寻址及容器、场运算、进程通信接口和相关头文件。`src/OpenFOAM/global/profiling/` 是上游自带模块。`src/Pstream/mpi/` 是 OpenFOAM 对 MPI 的调用代码。
- **上游元数据**包括许可、引用和贡献者文件，共 3 项。仓库首页、`docs/` 中的说明和索引为独立整理。
- 未收录完整 OpenFOAM 工程、预处理算例、运行字典、编译工具链和外部库。当调用链超出这里的选取范围时，可用表中的上游提交继续查找。

## 大小写处理

上游 Linux 目录允许仅靠大小写区分文件。为了让普通 macOS 和 Windows 文件系统也能完整检出，以下位置增加了中间目录。表中左右两列都相对于 OpenFOAM 根目录。多次映射的地方以最具体的一行为准。

| 上游原路径 | 本仓库保存路径 |
|---|---|
| `src/OpenFOAM/matrices/lduMatrix/` | 原样保留，小写 l |
| `src/OpenFOAM/matrices/LduMatrix/` | `src/OpenFOAM/matrices/template/LduMatrix/` |
| `src/OpenFOAM/matrices/LduMatrix/LduMatrix/solverPerformance.{C,H}` | `src/OpenFOAM/matrices/template/LduMatrix/LduMatrix/case-variant/solverPerformance.{C,H}` |
| `src/OpenFOAM/db/Time/instant/Instant.H` | `src/OpenFOAM/db/Time/instant/case-variant/Instant.H` |
| `src/finiteVolume/finiteVolume/fvc/fvcDDt.{C,H}` | `src/finiteVolume/finiteVolume/fvc/case-variant/fvcDDt.{C,H}` |

共 40 个文件的保存路径与上游路径不同。所有文件名、内容、行号和 `#include` 保持原样。不要把额外的中间目录写进参赛副本的 `Make/files`。

## 怎样核对文件

[source-index.tsv](source-index.tsv) 按上游路径排序，每行记录分类、仓库相对路径、上游原路径、上游 Git blob SHA-1 和文件 SHA-256。`matrix-source` 表示来源在矩阵目录的实现和头文件，`matrix-doc` 表示该目录的说明资料。其余标注为 `read-only`、`build-reference` 或 `metadata`。分类只表示阅读用途，不代表某个文件在指定算例中必定执行。

在仓库根目录可用 Python 3 标准库检查每个文件，包括在没有 Git 历史的 ZIP 副本中。

```python
import csv
import hashlib
from pathlib import Path

with Path("docs/source-index.tsv").open(encoding="utf-8") as stream:
    rows = list(csv.DictReader(stream, delimiter="\t"))

assert len(rows) == 735
for row in rows:
    path = Path(row["repository_path"])
    data = path.read_bytes()
    assert hashlib.sha256(data).hexdigest() == row["sha256"], path
    header = b"blob %d\0" % len(data)
    assert hashlib.sha1(header + data).hexdigest() == row["upstream_blob_sha1"], path
print("Verified", len(rows), "upstream files")
```

此检查用于发现本地改动。独立确认来源时，还可以把 `upstream_path` 和 `upstream_blob_sha1` 对照同版本上游发布包的清单。

## 引用源码

引用时请注明上游版本、`upstream_path` 和行号。使用代码托管平台的固定提交链接，可使引用对应到同一份文件。
