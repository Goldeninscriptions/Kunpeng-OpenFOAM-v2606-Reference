# 矩阵目录逐文件索引

[首页](../README.md) · [赛题规则](CONTEST.md) · [机器可读清单](source-index.tsv)

**标注范围依据原始路径。** 共收录 v2606 的矩阵目录 212 个文件，包含 117 个 `.C`、94 个 `.H` 和 1 个 `.dox`。下表中的源码属于赛题允许优化的来源目录。实际提交只需所用副本，必须保留函数签名。末尾 doc 目录内的 `.dox` 和 `lduMatrixDoc.H` 都是说明资料。

表内每个文件名都是链接。链接文本按 Linux 原路径列出，前缀统一为 `$FOAM_SRC/OpenFOAM/matrices/`。点击打开本仓库对应的原版文件。引用时注意小写 `lduMatrix` 与大写 `LduMatrix` 分属不同实现。大写目录保存在 [template/LduMatrix](../src/OpenFOAM/matrices/template/LduMatrix/)，详见[路径映射](SOURCES.md)。

## 目录速查

| 上游相对目录 | 源文件数 | 目录内容 |
|---|---:|---|
| [`LduMatrix/`](../src/OpenFOAM/matrices/template/LduMatrix/) | 37 | 模板矩阵体系，注意区别大小写 |
| [`lduMatrix/lduAddressing/`](../src/OpenFOAM/matrices/lduMatrix/lduAddressing/) | 24 | 行和面的寻址、处理器及耦合接口 |
| [`lduMatrix/lduMatrix/`](../src/OpenFOAM/matrices/lduMatrix/lduMatrix/) | 9 | 矩阵乘法、残差、求解器选择与接口调度 |
| [`lduMatrix/preconditioners/`](../src/OpenFOAM/matrices/lduMatrix/preconditioners/) | 12 | 预条件器 |
| [`lduMatrix/smoothers/`](../src/OpenFOAM/matrices/lduMatrix/smoothers/) | 16 | 平滑器 |
| [`lduMatrix/solvers/`](../src/OpenFOAM/matrices/lduMatrix/solvers/) | 64 | 线性求解器及多重网格接口 |
| [其余矩阵模块](../src/OpenFOAM/matrices/) | 48 | 稠密矩阵、分解、数值控制等 |

## 文件清单

`lduMatrix/solvers` 的 GAMG 子树单独列出。文件数量描述目录覆盖范围，实际调用情况取决于求解器选择及矩阵类型。

### lduMatrix/smoothers · 16 个文件

| Linux 原路径（相对 matrices） | 用途 |
|---|---|
| [`lduMatrix/smoothers/DIC/DICSmoother.C`](../src/OpenFOAM/matrices/lduMatrix/smoothers/DIC/DICSmoother.C) | 范围内源码 |
| [`lduMatrix/smoothers/DIC/DICSmoother.H`](../src/OpenFOAM/matrices/lduMatrix/smoothers/DIC/DICSmoother.H) | 范围内源码 |
| [`lduMatrix/smoothers/DICGaussSeidel/DICGaussSeidelSmoother.C`](../src/OpenFOAM/matrices/lduMatrix/smoothers/DICGaussSeidel/DICGaussSeidelSmoother.C) | 范围内源码 |
| [`lduMatrix/smoothers/DICGaussSeidel/DICGaussSeidelSmoother.H`](../src/OpenFOAM/matrices/lduMatrix/smoothers/DICGaussSeidel/DICGaussSeidelSmoother.H) | 范围内源码 |
| [`lduMatrix/smoothers/DILU/DILUSmoother.C`](../src/OpenFOAM/matrices/lduMatrix/smoothers/DILU/DILUSmoother.C) | 范围内源码 |
| [`lduMatrix/smoothers/DILU/DILUSmoother.H`](../src/OpenFOAM/matrices/lduMatrix/smoothers/DILU/DILUSmoother.H) | 范围内源码 |
| [`lduMatrix/smoothers/DILUGaussSeidel/DILUGaussSeidelSmoother.C`](../src/OpenFOAM/matrices/lduMatrix/smoothers/DILUGaussSeidel/DILUGaussSeidelSmoother.C) | 范围内源码 |
| [`lduMatrix/smoothers/DILUGaussSeidel/DILUGaussSeidelSmoother.H`](../src/OpenFOAM/matrices/lduMatrix/smoothers/DILUGaussSeidel/DILUGaussSeidelSmoother.H) | 范围内源码 |
| [`lduMatrix/smoothers/FDIC/FDICSmoother.C`](../src/OpenFOAM/matrices/lduMatrix/smoothers/FDIC/FDICSmoother.C) | 范围内源码 |
| [`lduMatrix/smoothers/FDIC/FDICSmoother.H`](../src/OpenFOAM/matrices/lduMatrix/smoothers/FDIC/FDICSmoother.H) | 范围内源码 |
| [`lduMatrix/smoothers/GaussSeidel/GaussSeidelSmoother.C`](../src/OpenFOAM/matrices/lduMatrix/smoothers/GaussSeidel/GaussSeidelSmoother.C) | 范围内源码 |
| [`lduMatrix/smoothers/GaussSeidel/GaussSeidelSmoother.H`](../src/OpenFOAM/matrices/lduMatrix/smoothers/GaussSeidel/GaussSeidelSmoother.H) | 范围内源码 |
| [`lduMatrix/smoothers/nonBlockingGaussSeidel/nonBlockingGaussSeidelSmoother.C`](../src/OpenFOAM/matrices/lduMatrix/smoothers/nonBlockingGaussSeidel/nonBlockingGaussSeidelSmoother.C) | 范围内源码 |
| [`lduMatrix/smoothers/nonBlockingGaussSeidel/nonBlockingGaussSeidelSmoother.H`](../src/OpenFOAM/matrices/lduMatrix/smoothers/nonBlockingGaussSeidel/nonBlockingGaussSeidelSmoother.H) | 范围内源码 |
| [`lduMatrix/smoothers/symGaussSeidel/symGaussSeidelSmoother.C`](../src/OpenFOAM/matrices/lduMatrix/smoothers/symGaussSeidel/symGaussSeidelSmoother.C) | 范围内源码 |
| [`lduMatrix/smoothers/symGaussSeidel/symGaussSeidelSmoother.H`](../src/OpenFOAM/matrices/lduMatrix/smoothers/symGaussSeidel/symGaussSeidelSmoother.H) | 范围内源码 |

### lduMatrix/solvers（GAMG 另列） · 16 个文件

| Linux 原路径（相对 matrices） | 用途 |
|---|---|
| [`lduMatrix/solvers/FPCG/FPCG.C`](../src/OpenFOAM/matrices/lduMatrix/solvers/FPCG/FPCG.C) | 范围内源码 |
| [`lduMatrix/solvers/FPCG/FPCG.H`](../src/OpenFOAM/matrices/lduMatrix/solvers/FPCG/FPCG.H) | 范围内源码 |
| [`lduMatrix/solvers/PBiCG/PBiCG.C`](../src/OpenFOAM/matrices/lduMatrix/solvers/PBiCG/PBiCG.C) | 范围内源码 |
| [`lduMatrix/solvers/PBiCG/PBiCG.H`](../src/OpenFOAM/matrices/lduMatrix/solvers/PBiCG/PBiCG.H) | 范围内源码 |
| [`lduMatrix/solvers/PBiCGStab/PBiCGStab.C`](../src/OpenFOAM/matrices/lduMatrix/solvers/PBiCGStab/PBiCGStab.C) | 范围内源码 |
| [`lduMatrix/solvers/PBiCGStab/PBiCGStab.H`](../src/OpenFOAM/matrices/lduMatrix/solvers/PBiCGStab/PBiCGStab.H) | 范围内源码 |
| [`lduMatrix/solvers/PCG/PCG.C`](../src/OpenFOAM/matrices/lduMatrix/solvers/PCG/PCG.C) | 范围内源码 |
| [`lduMatrix/solvers/PCG/PCG.H`](../src/OpenFOAM/matrices/lduMatrix/solvers/PCG/PCG.H) | 范围内源码 |
| [`lduMatrix/solvers/PPCG/PPCG.C`](../src/OpenFOAM/matrices/lduMatrix/solvers/PPCG/PPCG.C) | 范围内源码 |
| [`lduMatrix/solvers/PPCG/PPCG.H`](../src/OpenFOAM/matrices/lduMatrix/solvers/PPCG/PPCG.H) | 范围内源码 |
| [`lduMatrix/solvers/PPCR/PPCR.C`](../src/OpenFOAM/matrices/lduMatrix/solvers/PPCR/PPCR.C) | 范围内源码 |
| [`lduMatrix/solvers/PPCR/PPCR.H`](../src/OpenFOAM/matrices/lduMatrix/solvers/PPCR/PPCR.H) | 范围内源码 |
| [`lduMatrix/solvers/diagonalSolver/diagonalSolver.C`](../src/OpenFOAM/matrices/lduMatrix/solvers/diagonalSolver/diagonalSolver.C) | 范围内源码 |
| [`lduMatrix/solvers/diagonalSolver/diagonalSolver.H`](../src/OpenFOAM/matrices/lduMatrix/solvers/diagonalSolver/diagonalSolver.H) | 范围内源码 |
| [`lduMatrix/solvers/smoothSolver/smoothSolver.C`](../src/OpenFOAM/matrices/lduMatrix/solvers/smoothSolver/smoothSolver.C) | 范围内源码 |
| [`lduMatrix/solvers/smoothSolver/smoothSolver.H`](../src/OpenFOAM/matrices/lduMatrix/solvers/smoothSolver/smoothSolver.H) | 范围内源码 |

### lduMatrix/solvers/GAMG · 48 个文件

| Linux 原路径（相对 matrices） | 用途 |
|---|---|
| [`lduMatrix/solvers/GAMG/GAMGAgglomerations/GAMGAgglomeration/GAMGAgglomerateLduAddressing.C`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/GAMGAgglomerations/GAMGAgglomeration/GAMGAgglomerateLduAddressing.C) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/GAMGAgglomerations/GAMGAgglomeration/GAMGAgglomeration.C`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/GAMGAgglomerations/GAMGAgglomeration/GAMGAgglomeration.C) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/GAMGAgglomerations/GAMGAgglomeration/GAMGAgglomeration.H`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/GAMGAgglomerations/GAMGAgglomeration/GAMGAgglomeration.H) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/GAMGAgglomerations/GAMGAgglomeration/GAMGAgglomerationTemplates.C`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/GAMGAgglomerations/GAMGAgglomeration/GAMGAgglomerationTemplates.C) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/GAMGAgglomerations/algebraicPairGAMGAgglomeration/algebraicPairGAMGAgglomeration.C`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/GAMGAgglomerations/algebraicPairGAMGAgglomeration/algebraicPairGAMGAgglomeration.C) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/GAMGAgglomerations/algebraicPairGAMGAgglomeration/algebraicPairGAMGAgglomeration.H`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/GAMGAgglomerations/algebraicPairGAMGAgglomeration/algebraicPairGAMGAgglomeration.H) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/GAMGAgglomerations/dummyAgglomeration/dummyAgglomeration.C`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/GAMGAgglomerations/dummyAgglomeration/dummyAgglomeration.C) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/GAMGAgglomerations/dummyAgglomeration/dummyAgglomeration.H`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/GAMGAgglomerations/dummyAgglomeration/dummyAgglomeration.H) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/GAMGAgglomerations/pairGAMGAgglomeration/pairGAMGAgglomerate.C`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/GAMGAgglomerations/pairGAMGAgglomeration/pairGAMGAgglomerate.C) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/GAMGAgglomerations/pairGAMGAgglomeration/pairGAMGAgglomeration.C`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/GAMGAgglomerations/pairGAMGAgglomeration/pairGAMGAgglomeration.C) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/GAMGAgglomerations/pairGAMGAgglomeration/pairGAMGAgglomeration.H`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/GAMGAgglomerations/pairGAMGAgglomeration/pairGAMGAgglomeration.H) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/GAMGProcAgglomerations/GAMGProcAgglomeration/GAMGProcAgglomeration.C`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/GAMGProcAgglomerations/GAMGProcAgglomeration/GAMGProcAgglomeration.C) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/GAMGProcAgglomerations/GAMGProcAgglomeration/GAMGProcAgglomeration.H`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/GAMGProcAgglomerations/GAMGProcAgglomeration/GAMGProcAgglomeration.H) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/GAMGProcAgglomerations/eagerGAMGProcAgglomeration/eagerGAMGProcAgglomeration.C`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/GAMGProcAgglomerations/eagerGAMGProcAgglomeration/eagerGAMGProcAgglomeration.C) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/GAMGProcAgglomerations/eagerGAMGProcAgglomeration/eagerGAMGProcAgglomeration.H`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/GAMGProcAgglomerations/eagerGAMGProcAgglomeration/eagerGAMGProcAgglomeration.H) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/GAMGProcAgglomerations/manualGAMGProcAgglomeration/manualGAMGProcAgglomeration.C`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/GAMGProcAgglomerations/manualGAMGProcAgglomeration/manualGAMGProcAgglomeration.C) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/GAMGProcAgglomerations/manualGAMGProcAgglomeration/manualGAMGProcAgglomeration.H`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/GAMGProcAgglomerations/manualGAMGProcAgglomeration/manualGAMGProcAgglomeration.H) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/GAMGProcAgglomerations/masterCoarsestGAMGProcAgglomeration/masterCoarsestGAMGProcAgglomeration.C`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/GAMGProcAgglomerations/masterCoarsestGAMGProcAgglomeration/masterCoarsestGAMGProcAgglomeration.C) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/GAMGProcAgglomerations/masterCoarsestGAMGProcAgglomeration/masterCoarsestGAMGProcAgglomeration.H`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/GAMGProcAgglomerations/masterCoarsestGAMGProcAgglomeration/masterCoarsestGAMGProcAgglomeration.H) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/GAMGProcAgglomerations/noneGAMGProcAgglomeration/noneGAMGProcAgglomeration.C`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/GAMGProcAgglomerations/noneGAMGProcAgglomeration/noneGAMGProcAgglomeration.C) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/GAMGProcAgglomerations/noneGAMGProcAgglomeration/noneGAMGProcAgglomeration.H`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/GAMGProcAgglomerations/noneGAMGProcAgglomeration/noneGAMGProcAgglomeration.H) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/GAMGProcAgglomerations/procFacesGAMGProcAgglomeration/procFacesGAMGProcAgglomeration.C`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/GAMGProcAgglomerations/procFacesGAMGProcAgglomeration/procFacesGAMGProcAgglomeration.C) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/GAMGProcAgglomerations/procFacesGAMGProcAgglomeration/procFacesGAMGProcAgglomeration.H`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/GAMGProcAgglomerations/procFacesGAMGProcAgglomeration/procFacesGAMGProcAgglomeration.H) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/GAMGSolver.C`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/GAMGSolver.C) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/GAMGSolver.H`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/GAMGSolver.H) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/GAMGSolverAgglomerateMatrix.C`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/GAMGSolverAgglomerateMatrix.C) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/GAMGSolverInterpolate.C`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/GAMGSolverInterpolate.C) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/GAMGSolverScale.C`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/GAMGSolverScale.C) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/GAMGSolverSolve.C`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/GAMGSolverSolve.C) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/interfaceFields/GAMGInterfaceField/GAMGInterfaceField.C`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/interfaceFields/GAMGInterfaceField/GAMGInterfaceField.C) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/interfaceFields/GAMGInterfaceField/GAMGInterfaceField.H`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/interfaceFields/GAMGInterfaceField/GAMGInterfaceField.H) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/interfaceFields/GAMGInterfaceField/GAMGInterfaceFieldNew.C`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/interfaceFields/GAMGInterfaceField/GAMGInterfaceFieldNew.C) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/interfaceFields/cyclicGAMGInterfaceField/cyclicGAMGInterfaceField.C`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/interfaceFields/cyclicGAMGInterfaceField/cyclicGAMGInterfaceField.C) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/interfaceFields/cyclicGAMGInterfaceField/cyclicGAMGInterfaceField.H`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/interfaceFields/cyclicGAMGInterfaceField/cyclicGAMGInterfaceField.H) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/interfaceFields/processorCyclicGAMGInterfaceField/processorCyclicGAMGInterfaceField.C`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/interfaceFields/processorCyclicGAMGInterfaceField/processorCyclicGAMGInterfaceField.C) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/interfaceFields/processorCyclicGAMGInterfaceField/processorCyclicGAMGInterfaceField.H`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/interfaceFields/processorCyclicGAMGInterfaceField/processorCyclicGAMGInterfaceField.H) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/interfaceFields/processorGAMGInterfaceField/processorGAMGInterfaceField.C`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/interfaceFields/processorGAMGInterfaceField/processorGAMGInterfaceField.C) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/interfaceFields/processorGAMGInterfaceField/processorGAMGInterfaceField.H`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/interfaceFields/processorGAMGInterfaceField/processorGAMGInterfaceField.H) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/interfaces/GAMGInterface/GAMGInterface.C`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/interfaces/GAMGInterface/GAMGInterface.C) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/interfaces/GAMGInterface/GAMGInterface.H`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/interfaces/GAMGInterface/GAMGInterface.H) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/interfaces/GAMGInterface/GAMGInterfaceNew.C`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/interfaces/GAMGInterface/GAMGInterfaceNew.C) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/interfaces/GAMGInterface/GAMGInterfaceTemplates.C`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/interfaces/GAMGInterface/GAMGInterfaceTemplates.C) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/interfaces/cyclicGAMGInterface/cyclicGAMGInterface.C`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/interfaces/cyclicGAMGInterface/cyclicGAMGInterface.C) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/interfaces/cyclicGAMGInterface/cyclicGAMGInterface.H`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/interfaces/cyclicGAMGInterface/cyclicGAMGInterface.H) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/interfaces/processorCyclicGAMGInterface/processorCyclicGAMGInterface.C`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/interfaces/processorCyclicGAMGInterface/processorCyclicGAMGInterface.C) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/interfaces/processorCyclicGAMGInterface/processorCyclicGAMGInterface.H`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/interfaces/processorCyclicGAMGInterface/processorCyclicGAMGInterface.H) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/interfaces/processorGAMGInterface/processorGAMGInterface.C`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/interfaces/processorGAMGInterface/processorGAMGInterface.C) | 范围内源码 |
| [`lduMatrix/solvers/GAMG/interfaces/processorGAMGInterface/processorGAMGInterface.H`](../src/OpenFOAM/matrices/lduMatrix/solvers/GAMG/interfaces/processorGAMGInterface/processorGAMGInterface.H) | 范围内源码 |

### lduMatrix/preconditioners · 12 个文件

| Linux 原路径（相对 matrices） | 用途 |
|---|---|
| [`lduMatrix/preconditioners/DICPreconditioner/DICPreconditioner.C`](../src/OpenFOAM/matrices/lduMatrix/preconditioners/DICPreconditioner/DICPreconditioner.C) | 范围内源码 |
| [`lduMatrix/preconditioners/DICPreconditioner/DICPreconditioner.H`](../src/OpenFOAM/matrices/lduMatrix/preconditioners/DICPreconditioner/DICPreconditioner.H) | 范围内源码 |
| [`lduMatrix/preconditioners/DILUPreconditioner/DILUPreconditioner.C`](../src/OpenFOAM/matrices/lduMatrix/preconditioners/DILUPreconditioner/DILUPreconditioner.C) | 范围内源码 |
| [`lduMatrix/preconditioners/DILUPreconditioner/DILUPreconditioner.H`](../src/OpenFOAM/matrices/lduMatrix/preconditioners/DILUPreconditioner/DILUPreconditioner.H) | 范围内源码 |
| [`lduMatrix/preconditioners/FDICPreconditioner/FDICPreconditioner.C`](../src/OpenFOAM/matrices/lduMatrix/preconditioners/FDICPreconditioner/FDICPreconditioner.C) | 范围内源码 |
| [`lduMatrix/preconditioners/FDICPreconditioner/FDICPreconditioner.H`](../src/OpenFOAM/matrices/lduMatrix/preconditioners/FDICPreconditioner/FDICPreconditioner.H) | 范围内源码 |
| [`lduMatrix/preconditioners/GAMGPreconditioner/GAMGPreconditioner.C`](../src/OpenFOAM/matrices/lduMatrix/preconditioners/GAMGPreconditioner/GAMGPreconditioner.C) | 范围内源码 |
| [`lduMatrix/preconditioners/GAMGPreconditioner/GAMGPreconditioner.H`](../src/OpenFOAM/matrices/lduMatrix/preconditioners/GAMGPreconditioner/GAMGPreconditioner.H) | 范围内源码 |
| [`lduMatrix/preconditioners/diagonalPreconditioner/diagonalPreconditioner.C`](../src/OpenFOAM/matrices/lduMatrix/preconditioners/diagonalPreconditioner/diagonalPreconditioner.C) | 范围内源码 |
| [`lduMatrix/preconditioners/diagonalPreconditioner/diagonalPreconditioner.H`](../src/OpenFOAM/matrices/lduMatrix/preconditioners/diagonalPreconditioner/diagonalPreconditioner.H) | 范围内源码 |
| [`lduMatrix/preconditioners/noPreconditioner/noPreconditioner.C`](../src/OpenFOAM/matrices/lduMatrix/preconditioners/noPreconditioner/noPreconditioner.C) | 范围内源码 |
| [`lduMatrix/preconditioners/noPreconditioner/noPreconditioner.H`](../src/OpenFOAM/matrices/lduMatrix/preconditioners/noPreconditioner/noPreconditioner.H) | 范围内源码 |

### lduMatrix/lduMatrix · 9 个文件

| Linux 原路径（相对 matrices） | 用途 |
|---|---|
| [`lduMatrix/lduMatrix/lduMatrix.C`](../src/OpenFOAM/matrices/lduMatrix/lduMatrix/lduMatrix.C) | 范围内源码 |
| [`lduMatrix/lduMatrix/lduMatrix.H`](../src/OpenFOAM/matrices/lduMatrix/lduMatrix/lduMatrix.H) | 范围内源码 |
| [`lduMatrix/lduMatrix/lduMatrixATmul.C`](../src/OpenFOAM/matrices/lduMatrix/lduMatrix/lduMatrixATmul.C) | 范围内源码 |
| [`lduMatrix/lduMatrix/lduMatrixOperations.C`](../src/OpenFOAM/matrices/lduMatrix/lduMatrix/lduMatrixOperations.C) | 范围内源码 |
| [`lduMatrix/lduMatrix/lduMatrixPreconditioner.C`](../src/OpenFOAM/matrices/lduMatrix/lduMatrix/lduMatrixPreconditioner.C) | 范围内源码 |
| [`lduMatrix/lduMatrix/lduMatrixSmoother.C`](../src/OpenFOAM/matrices/lduMatrix/lduMatrix/lduMatrixSmoother.C) | 范围内源码 |
| [`lduMatrix/lduMatrix/lduMatrixSolver.C`](../src/OpenFOAM/matrices/lduMatrix/lduMatrix/lduMatrixSolver.C) | 范围内源码 |
| [`lduMatrix/lduMatrix/lduMatrixTemplates.C`](../src/OpenFOAM/matrices/lduMatrix/lduMatrix/lduMatrixTemplates.C) | 范围内源码 |
| [`lduMatrix/lduMatrix/lduMatrixUpdateMatrixInterfaces.C`](../src/OpenFOAM/matrices/lduMatrix/lduMatrix/lduMatrixUpdateMatrixInterfaces.C) | 范围内源码 |

### lduMatrix/lduAddressing · 24 个文件

| Linux 原路径（相对 matrices） | 用途 |
|---|---|
| [`lduMatrix/lduAddressing/lduAddressing.C`](../src/OpenFOAM/matrices/lduMatrix/lduAddressing/lduAddressing.C) | 范围内源码 |
| [`lduMatrix/lduAddressing/lduAddressing.H`](../src/OpenFOAM/matrices/lduMatrix/lduAddressing/lduAddressing.H) | 范围内源码 |
| [`lduMatrix/lduAddressing/lduAddressingTemplates.C`](../src/OpenFOAM/matrices/lduMatrix/lduAddressing/lduAddressingTemplates.C) | 范围内源码 |
| [`lduMatrix/lduAddressing/lduInterface/cyclicLduInterface.C`](../src/OpenFOAM/matrices/lduMatrix/lduAddressing/lduInterface/cyclicLduInterface.C) | 范围内源码 |
| [`lduMatrix/lduAddressing/lduInterface/cyclicLduInterface.H`](../src/OpenFOAM/matrices/lduMatrix/lduAddressing/lduInterface/cyclicLduInterface.H) | 范围内源码 |
| [`lduMatrix/lduAddressing/lduInterface/lduCalculatedProcessorField/lduCalculatedProcessorField.C`](../src/OpenFOAM/matrices/lduMatrix/lduAddressing/lduInterface/lduCalculatedProcessorField/lduCalculatedProcessorField.C) | 范围内源码 |
| [`lduMatrix/lduAddressing/lduInterface/lduCalculatedProcessorField/lduCalculatedProcessorField.H`](../src/OpenFOAM/matrices/lduMatrix/lduAddressing/lduInterface/lduCalculatedProcessorField/lduCalculatedProcessorField.H) | 范围内源码 |
| [`lduMatrix/lduAddressing/lduInterface/lduInterface.C`](../src/OpenFOAM/matrices/lduMatrix/lduAddressing/lduInterface/lduInterface.C) | 范围内源码 |
| [`lduMatrix/lduAddressing/lduInterface/lduInterface.H`](../src/OpenFOAM/matrices/lduMatrix/lduAddressing/lduInterface/lduInterface.H) | 范围内源码 |
| [`lduMatrix/lduAddressing/lduInterface/lduInterfacePtrsList.H`](../src/OpenFOAM/matrices/lduMatrix/lduAddressing/lduInterface/lduInterfacePtrsList.H) | 范围内源码 |
| [`lduMatrix/lduAddressing/lduInterface/lduPrimitiveProcessorInterface.C`](../src/OpenFOAM/matrices/lduMatrix/lduAddressing/lduInterface/lduPrimitiveProcessorInterface.C) | 范围内源码 |
| [`lduMatrix/lduAddressing/lduInterface/lduPrimitiveProcessorInterface.H`](../src/OpenFOAM/matrices/lduMatrix/lduAddressing/lduInterface/lduPrimitiveProcessorInterface.H) | 范围内源码 |
| [`lduMatrix/lduAddressing/lduInterface/processorLduInterface.C`](../src/OpenFOAM/matrices/lduMatrix/lduAddressing/lduInterface/processorLduInterface.C) | 范围内源码 |
| [`lduMatrix/lduAddressing/lduInterface/processorLduInterface.H`](../src/OpenFOAM/matrices/lduMatrix/lduAddressing/lduInterface/processorLduInterface.H) | 范围内源码 |
| [`lduMatrix/lduAddressing/lduInterface/processorLduInterfaceTemplates.C`](../src/OpenFOAM/matrices/lduMatrix/lduAddressing/lduInterface/processorLduInterfaceTemplates.C) | 范围内源码 |
| [`lduMatrix/lduAddressing/lduInterfaceFields/cyclicLduInterfaceField/cyclicLduInterfaceField.C`](../src/OpenFOAM/matrices/lduMatrix/lduAddressing/lduInterfaceFields/cyclicLduInterfaceField/cyclicLduInterfaceField.C) | 范围内源码 |
| [`lduMatrix/lduAddressing/lduInterfaceFields/cyclicLduInterfaceField/cyclicLduInterfaceField.H`](../src/OpenFOAM/matrices/lduMatrix/lduAddressing/lduInterfaceFields/cyclicLduInterfaceField/cyclicLduInterfaceField.H) | 范围内源码 |
| [`lduMatrix/lduAddressing/lduInterfaceFields/lduInterfaceField/lduInterfaceField.C`](../src/OpenFOAM/matrices/lduMatrix/lduAddressing/lduInterfaceFields/lduInterfaceField/lduInterfaceField.C) | 范围内源码 |
| [`lduMatrix/lduAddressing/lduInterfaceFields/lduInterfaceField/lduInterfaceField.H`](../src/OpenFOAM/matrices/lduMatrix/lduAddressing/lduInterfaceFields/lduInterfaceField/lduInterfaceField.H) | 范围内源码 |
| [`lduMatrix/lduAddressing/lduInterfaceFields/lduInterfaceField/lduInterfaceFieldPtrsList.H`](../src/OpenFOAM/matrices/lduMatrix/lduAddressing/lduInterfaceFields/lduInterfaceField/lduInterfaceFieldPtrsList.H) | 范围内源码 |
| [`lduMatrix/lduAddressing/lduInterfaceFields/lduInterfaceField/lduInterfaceFieldTemplates.C`](../src/OpenFOAM/matrices/lduMatrix/lduAddressing/lduInterfaceFields/lduInterfaceField/lduInterfaceFieldTemplates.C) | 范围内源码 |
| [`lduMatrix/lduAddressing/lduInterfaceFields/processorLduInterfaceField/processorLduInterfaceField.C`](../src/OpenFOAM/matrices/lduMatrix/lduAddressing/lduInterfaceFields/processorLduInterfaceField/processorLduInterfaceField.C) | 范围内源码 |
| [`lduMatrix/lduAddressing/lduInterfaceFields/processorLduInterfaceField/processorLduInterfaceField.H`](../src/OpenFOAM/matrices/lduMatrix/lduAddressing/lduInterfaceFields/processorLduInterfaceField/processorLduInterfaceField.H) | 范围内源码 |
| [`lduMatrix/lduAddressing/lduSchedule/lduSchedule.H`](../src/OpenFOAM/matrices/lduMatrix/lduAddressing/lduSchedule/lduSchedule.H) | 范围内源码 |

### LduMatrix · 37 个文件

| Linux 原路径（相对 matrices） | 用途 |
|---|---|
| [`LduMatrix/LduMatrix/LduInterfaceField/LduInterfaceField.H`](../src/OpenFOAM/matrices/template/LduMatrix/LduMatrix/LduInterfaceField/LduInterfaceField.H) | 范围内源码 |
| [`LduMatrix/LduMatrix/LduInterfaceField/LduInterfaceFieldPtrsList.H`](../src/OpenFOAM/matrices/template/LduMatrix/LduMatrix/LduInterfaceField/LduInterfaceFieldPtrsList.H) | 范围内源码 |
| [`LduMatrix/LduMatrix/LduInterfaceField/LduInterfaceFields.C`](../src/OpenFOAM/matrices/template/LduMatrix/LduMatrix/LduInterfaceField/LduInterfaceFields.C) | 范围内源码 |
| [`LduMatrix/LduMatrix/LduMatrix.C`](../src/OpenFOAM/matrices/template/LduMatrix/LduMatrix/LduMatrix.C) | 范围内源码 |
| [`LduMatrix/LduMatrix/LduMatrix.H`](../src/OpenFOAM/matrices/template/LduMatrix/LduMatrix/LduMatrix.H) | 范围内源码 |
| [`LduMatrix/LduMatrix/LduMatrixATmul.C`](../src/OpenFOAM/matrices/template/LduMatrix/LduMatrix/LduMatrixATmul.C) | 范围内源码 |
| [`LduMatrix/LduMatrix/LduMatrixOperations.C`](../src/OpenFOAM/matrices/template/LduMatrix/LduMatrix/LduMatrixOperations.C) | 范围内源码 |
| [`LduMatrix/LduMatrix/LduMatrixPreconditioner.C`](../src/OpenFOAM/matrices/template/LduMatrix/LduMatrix/LduMatrixPreconditioner.C) | 范围内源码 |
| [`LduMatrix/LduMatrix/LduMatrixSmoother.C`](../src/OpenFOAM/matrices/template/LduMatrix/LduMatrix/LduMatrixSmoother.C) | 范围内源码 |
| [`LduMatrix/LduMatrix/LduMatrixSolver.C`](../src/OpenFOAM/matrices/template/LduMatrix/LduMatrix/LduMatrixSolver.C) | 范围内源码 |
| [`LduMatrix/LduMatrix/LduMatrixUpdateMatrixInterfaces.C`](../src/OpenFOAM/matrices/template/LduMatrix/LduMatrix/LduMatrixUpdateMatrixInterfaces.C) | 范围内源码 |
| [`LduMatrix/LduMatrix/SolverPerformance.C`](../src/OpenFOAM/matrices/template/LduMatrix/LduMatrix/SolverPerformance.C) | 范围内源码 |
| [`LduMatrix/LduMatrix/SolverPerformance.H`](../src/OpenFOAM/matrices/template/LduMatrix/LduMatrix/SolverPerformance.H) | 范围内源码 |
| [`LduMatrix/LduMatrix/lduMatrices.C`](../src/OpenFOAM/matrices/template/LduMatrix/LduMatrix/lduMatrices.C) | 范围内源码 |
| [`LduMatrix/LduMatrix/solverPerformance.C`](../src/OpenFOAM/matrices/template/LduMatrix/LduMatrix/case-variant/solverPerformance.C) | 范围内源码 |
| [`LduMatrix/LduMatrix/solverPerformance.H`](../src/OpenFOAM/matrices/template/LduMatrix/LduMatrix/case-variant/solverPerformance.H) | 范围内源码 |
| [`LduMatrix/Preconditioners/DILUPreconditioner/TDILUPreconditioner.C`](../src/OpenFOAM/matrices/template/LduMatrix/Preconditioners/DILUPreconditioner/TDILUPreconditioner.C) | 范围内源码 |
| [`LduMatrix/Preconditioners/DILUPreconditioner/TDILUPreconditioner.H`](../src/OpenFOAM/matrices/template/LduMatrix/Preconditioners/DILUPreconditioner/TDILUPreconditioner.H) | 范围内源码 |
| [`LduMatrix/Preconditioners/DiagonalPreconditioner/DiagonalPreconditioner.C`](../src/OpenFOAM/matrices/template/LduMatrix/Preconditioners/DiagonalPreconditioner/DiagonalPreconditioner.C) | 范围内源码 |
| [`LduMatrix/Preconditioners/DiagonalPreconditioner/DiagonalPreconditioner.H`](../src/OpenFOAM/matrices/template/LduMatrix/Preconditioners/DiagonalPreconditioner/DiagonalPreconditioner.H) | 范围内源码 |
| [`LduMatrix/Preconditioners/NoPreconditioner/NoPreconditioner.C`](../src/OpenFOAM/matrices/template/LduMatrix/Preconditioners/NoPreconditioner/NoPreconditioner.C) | 范围内源码 |
| [`LduMatrix/Preconditioners/NoPreconditioner/NoPreconditioner.H`](../src/OpenFOAM/matrices/template/LduMatrix/Preconditioners/NoPreconditioner/NoPreconditioner.H) | 范围内源码 |
| [`LduMatrix/Preconditioners/lduPreconditioners.C`](../src/OpenFOAM/matrices/template/LduMatrix/Preconditioners/lduPreconditioners.C) | 范围内源码 |
| [`LduMatrix/Smoothers/GaussSeidel/TGaussSeidelSmoother.C`](../src/OpenFOAM/matrices/template/LduMatrix/Smoothers/GaussSeidel/TGaussSeidelSmoother.C) | 范围内源码 |
| [`LduMatrix/Smoothers/GaussSeidel/TGaussSeidelSmoother.H`](../src/OpenFOAM/matrices/template/LduMatrix/Smoothers/GaussSeidel/TGaussSeidelSmoother.H) | 范围内源码 |
| [`LduMatrix/Smoothers/lduSmoothers.C`](../src/OpenFOAM/matrices/template/LduMatrix/Smoothers/lduSmoothers.C) | 范围内源码 |
| [`LduMatrix/Solvers/DiagonalSolver/DiagonalSolver.C`](../src/OpenFOAM/matrices/template/LduMatrix/Solvers/DiagonalSolver/DiagonalSolver.C) | 范围内源码 |
| [`LduMatrix/Solvers/DiagonalSolver/DiagonalSolver.H`](../src/OpenFOAM/matrices/template/LduMatrix/Solvers/DiagonalSolver/DiagonalSolver.H) | 范围内源码 |
| [`LduMatrix/Solvers/PBiCCCG/PBiCCCG.C`](../src/OpenFOAM/matrices/template/LduMatrix/Solvers/PBiCCCG/PBiCCCG.C) | 范围内源码 |
| [`LduMatrix/Solvers/PBiCCCG/PBiCCCG.H`](../src/OpenFOAM/matrices/template/LduMatrix/Solvers/PBiCCCG/PBiCCCG.H) | 范围内源码 |
| [`LduMatrix/Solvers/PBiCICG/PBiCICG.C`](../src/OpenFOAM/matrices/template/LduMatrix/Solvers/PBiCICG/PBiCICG.C) | 范围内源码 |
| [`LduMatrix/Solvers/PBiCICG/PBiCICG.H`](../src/OpenFOAM/matrices/template/LduMatrix/Solvers/PBiCICG/PBiCICG.H) | 范围内源码 |
| [`LduMatrix/Solvers/PCICG/PCICG.C`](../src/OpenFOAM/matrices/template/LduMatrix/Solvers/PCICG/PCICG.C) | 范围内源码 |
| [`LduMatrix/Solvers/PCICG/PCICG.H`](../src/OpenFOAM/matrices/template/LduMatrix/Solvers/PCICG/PCICG.H) | 范围内源码 |
| [`LduMatrix/Solvers/SmoothSolver/SmoothSolver.C`](../src/OpenFOAM/matrices/template/LduMatrix/Solvers/SmoothSolver/SmoothSolver.C) | 范围内源码 |
| [`LduMatrix/Solvers/SmoothSolver/SmoothSolver.H`](../src/OpenFOAM/matrices/template/LduMatrix/Solvers/SmoothSolver/SmoothSolver.H) | 范围内源码 |
| [`LduMatrix/Solvers/lduSolvers.C`](../src/OpenFOAM/matrices/template/LduMatrix/Solvers/lduSolvers.C) | 范围内源码 |

### DiagonalMatrix · 2 个文件

| Linux 原路径（相对 matrices） | 用途 |
|---|---|
| [`DiagonalMatrix/DiagonalMatrix.C`](../src/OpenFOAM/matrices/DiagonalMatrix/DiagonalMatrix.C) | 范围内源码 |
| [`DiagonalMatrix/DiagonalMatrix.H`](../src/OpenFOAM/matrices/DiagonalMatrix/DiagonalMatrix.H) | 范围内源码 |

### EigenMatrix · 2 个文件

| Linux 原路径（相对 matrices） | 用途 |
|---|---|
| [`EigenMatrix/EigenMatrix.C`](../src/OpenFOAM/matrices/EigenMatrix/EigenMatrix.C) | 范围内源码 |
| [`EigenMatrix/EigenMatrix.H`](../src/OpenFOAM/matrices/EigenMatrix/EigenMatrix.H) | 范围内源码 |

### LLTMatrix · 2 个文件

| Linux 原路径（相对 matrices） | 用途 |
|---|---|
| [`LLTMatrix/LLTMatrix.C`](../src/OpenFOAM/matrices/LLTMatrix/LLTMatrix.C) | 范围内源码 |
| [`LLTMatrix/LLTMatrix.H`](../src/OpenFOAM/matrices/LLTMatrix/LLTMatrix.H) | 范围内源码 |

### LUscalarMatrix · 7 个文件

| Linux 原路径（相对 matrices） | 用途 |
|---|---|
| [`LUscalarMatrix/LUscalarMatrix.C`](../src/OpenFOAM/matrices/LUscalarMatrix/LUscalarMatrix.C) | 范围内源码 |
| [`LUscalarMatrix/LUscalarMatrix.H`](../src/OpenFOAM/matrices/LUscalarMatrix/LUscalarMatrix.H) | 范围内源码 |
| [`LUscalarMatrix/LUscalarMatrixTemplates.C`](../src/OpenFOAM/matrices/LUscalarMatrix/LUscalarMatrixTemplates.C) | 范围内源码 |
| [`LUscalarMatrix/procLduInterface.C`](../src/OpenFOAM/matrices/LUscalarMatrix/procLduInterface.C) | 范围内源码 |
| [`LUscalarMatrix/procLduInterface.H`](../src/OpenFOAM/matrices/LUscalarMatrix/procLduInterface.H) | 范围内源码 |
| [`LUscalarMatrix/procLduMatrix.C`](../src/OpenFOAM/matrices/LUscalarMatrix/procLduMatrix.C) | 范围内源码 |
| [`LUscalarMatrix/procLduMatrix.H`](../src/OpenFOAM/matrices/LUscalarMatrix/procLduMatrix.H) | 范围内源码 |

### Matrix · 6 个文件

| Linux 原路径（相对 matrices） | 用途 |
|---|---|
| [`Matrix/Matrix.C`](../src/OpenFOAM/matrices/Matrix/Matrix.C) | 范围内源码 |
| [`Matrix/Matrix.H`](../src/OpenFOAM/matrices/Matrix/Matrix.H) | 范围内源码 |
| [`Matrix/MatrixI.H`](../src/OpenFOAM/matrices/Matrix/MatrixI.H) | 范围内源码 |
| [`Matrix/MatrixIO.C`](../src/OpenFOAM/matrices/Matrix/MatrixIO.C) | 范围内源码 |
| [`Matrix/MatrixTools.C`](../src/OpenFOAM/matrices/Matrix/MatrixTools.C) | 范围内源码 |
| [`Matrix/MatrixTools.H`](../src/OpenFOAM/matrices/Matrix/MatrixTools.H) | 范围内源码 |

### MatrixBlock · 3 个文件

| Linux 原路径（相对 matrices） | 用途 |
|---|---|
| [`MatrixBlock/MatrixBlock.C`](../src/OpenFOAM/matrices/MatrixBlock/MatrixBlock.C) | 范围内源码 |
| [`MatrixBlock/MatrixBlock.H`](../src/OpenFOAM/matrices/MatrixBlock/MatrixBlock.H) | 范围内源码 |
| [`MatrixBlock/MatrixBlockI.H`](../src/OpenFOAM/matrices/MatrixBlock/MatrixBlockI.H) | 范围内源码 |

### QRMatrix · 3 个文件

| Linux 原路径（相对 matrices） | 用途 |
|---|---|
| [`QRMatrix/QRMatrix.C`](../src/OpenFOAM/matrices/QRMatrix/QRMatrix.C) | 范围内源码 |
| [`QRMatrix/QRMatrix.H`](../src/OpenFOAM/matrices/QRMatrix/QRMatrix.H) | 范围内源码 |
| [`QRMatrix/QRMatrixI.H`](../src/OpenFOAM/matrices/QRMatrix/QRMatrixI.H) | 范围内源码 |

### RectangularMatrix · 2 个文件

| Linux 原路径（相对 matrices） | 用途 |
|---|---|
| [`RectangularMatrix/RectangularMatrix.H`](../src/OpenFOAM/matrices/RectangularMatrix/RectangularMatrix.H) | 范围内源码 |
| [`RectangularMatrix/RectangularMatrixI.H`](../src/OpenFOAM/matrices/RectangularMatrix/RectangularMatrixI.H) | 范围内源码 |

### SquareMatrix · 3 个文件

| Linux 原路径（相对 matrices） | 用途 |
|---|---|
| [`SquareMatrix/SquareMatrix.C`](../src/OpenFOAM/matrices/SquareMatrix/SquareMatrix.C) | 范围内源码 |
| [`SquareMatrix/SquareMatrix.H`](../src/OpenFOAM/matrices/SquareMatrix/SquareMatrix.H) | 范围内源码 |
| [`SquareMatrix/SquareMatrixI.H`](../src/OpenFOAM/matrices/SquareMatrix/SquareMatrixI.H) | 范围内源码 |

### SymmetricSquareMatrix · 3 个文件

| Linux 原路径（相对 matrices） | 用途 |
|---|---|
| [`SymmetricSquareMatrix/SymmetricSquareMatrix.C`](../src/OpenFOAM/matrices/SymmetricSquareMatrix/SymmetricSquareMatrix.C) | 范围内源码 |
| [`SymmetricSquareMatrix/SymmetricSquareMatrix.H`](../src/OpenFOAM/matrices/SymmetricSquareMatrix/SymmetricSquareMatrix.H) | 范围内源码 |
| [`SymmetricSquareMatrix/SymmetricSquareMatrixI.H`](../src/OpenFOAM/matrices/SymmetricSquareMatrix/SymmetricSquareMatrixI.H) | 范围内源码 |

### scalarMatrices · 5 个文件

| Linux 原路径（相对 matrices） | 用途 |
|---|---|
| [`scalarMatrices/SVD/SVD.C`](../src/OpenFOAM/matrices/scalarMatrices/SVD/SVD.C) | 范围内源码 |
| [`scalarMatrices/SVD/SVD.H`](../src/OpenFOAM/matrices/scalarMatrices/SVD/SVD.H) | 范围内源码 |
| [`scalarMatrices/scalarMatrices.C`](../src/OpenFOAM/matrices/scalarMatrices/scalarMatrices.C) | 范围内源码 |
| [`scalarMatrices/scalarMatrices.H`](../src/OpenFOAM/matrices/scalarMatrices/scalarMatrices.H) | 范围内源码 |
| [`scalarMatrices/scalarMatricesTemplates.C`](../src/OpenFOAM/matrices/scalarMatrices/scalarMatricesTemplates.C) | 范围内源码 |

### schemes · 3 个文件

| Linux 原路径（相对 matrices） | 用途 |
|---|---|
| [`schemes/schemesLookup.C`](../src/OpenFOAM/matrices/schemes/schemesLookup.C) | 范围内源码 |
| [`schemes/schemesLookup.H`](../src/OpenFOAM/matrices/schemes/schemesLookup.H) | 范围内源码 |
| [`schemes/schemesLookupDetail.C`](../src/OpenFOAM/matrices/schemes/schemesLookupDetail.C) | 范围内源码 |

### simpleMatrix · 2 个文件

| Linux 原路径（相对 matrices） | 用途 |
|---|---|
| [`simpleMatrix/simpleMatrix.C`](../src/OpenFOAM/matrices/simpleMatrix/simpleMatrix.C) | 范围内源码 |
| [`simpleMatrix/simpleMatrix.H`](../src/OpenFOAM/matrices/simpleMatrix/simpleMatrix.H) | 范围内源码 |

### solution · 3 个文件

| Linux 原路径（相对 matrices） | 用途 |
|---|---|
| [`solution/solution.C`](../src/OpenFOAM/matrices/solution/solution.C) | 范围内源码 |
| [`solution/solution.H`](../src/OpenFOAM/matrices/solution/solution.H) | 范围内源码 |
| [`solution/solutionTemplates.C`](../src/OpenFOAM/matrices/solution/solutionTemplates.C) | 范围内源码 |

### tolerances · 2 个文件

| Linux 原路径（相对 matrices） | 用途 |
|---|---|
| [`tolerances/tolerances.C`](../src/OpenFOAM/matrices/tolerances/tolerances.C) | 范围内源码 |
| [`tolerances/tolerances.H`](../src/OpenFOAM/matrices/tolerances/tolerances.H) | 范围内源码 |

### lduMatrix/doc · 2 个文件

| Linux 原路径（相对 matrices） | 用途 |
|---|---|
| [`lduMatrix/doc/lduMatrix.dox`](../src/OpenFOAM/matrices/lduMatrix/doc/lduMatrix.dox) | 只读文档 |
| [`lduMatrix/doc/lduMatrixDoc.H`](../src/OpenFOAM/matrices/lduMatrix/doc/lduMatrixDoc.H) | 只读文档 |
