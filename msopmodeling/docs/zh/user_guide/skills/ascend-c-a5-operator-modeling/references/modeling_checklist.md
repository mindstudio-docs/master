# 从 Ascend C 源码到 msopmodeling 工程算子

## 从公开输入追到 kernel

先固定用户指定的源码 revision、msopmodeling revision、未提交的相关改动、目标 SoC 和一组输入。只给出算子名时，在工作区或对应的官方 `ops-transformer`、`ops-nn`、`ops-math`、`ops-cv` 仓库定位实现。一个仓库内可能同时有不同架构、模板和 API 入口，记录实际选中路径的文件和符号。

| 阅读位置 | 需要回答的问题 |
| --- | --- |
| 公开 API、`op_host/*_def.cpp`、推形状代码 | 有哪些输入输出、dtype、layout、attrs、可选参数？长度、索引等实际值从哪里传入？ |
| host 校验、tiling 及 host UT | 哪个条件会拒绝输入？哪个谓词产生 tiling key？tile 大小、blockDim、workspace 字节如何计算？检查阈值前、阈值处和阈值后。 |
| kernel 入口、模板分派及架构目录 | 这个 key 在目标 SoC 上实例化哪个 kernel？沿入口追到实际执行的循环、搬运和同步。模板声明只列出候选。 |
| [msopmodeling 硬件配置](../../../../../../src/msopmodeling/_internal/core/config/arc_config) | 核对 `OperatorInput.target`、`spec_name`、CUBE/VEC 数、频率、存储和带宽。设备容量取自目标配置，实际启动数取自 host 或 case。统计全芯片参与主计算的核数和动态指令数前，用完整运行核对 trace 是否覆盖执行计划的全部参与组。[全芯片与关键核 trace](validation.md#全芯片与关键核-trace) |

用一行记录一种调度或数据流。相同计算若在预取、归并、写回或核映射上有差异，仍需分行。仅支持固定 shape 时写出这个边界。下表以 Lightning Indexer 为例。先用目标源码确认这些条件，再逐项检查当前 [A5 Wrapper](../../../../../../src/msopmodeling/_internal/ops/eng/a5/lightning_indexer/operator.py) 的 `_input_check`、`_dynamic_shape_assign` 和 DSL 选择。表中场景用于设计回归，不代表现有实现已覆盖全部组合。

| 公开条件 | host / kernel 路径 | 对模型及测试的影响 |
| --- | --- | --- |
| TND，带实际累计长度 | 按 batch 还原有效长度并分配 query group | 例如累计 query 长度 `[4, 8]` 对应两个长度为 4 的 batch。用 formal 输入核对符号和输出形状。 |
| 分页 key，`return_values=True` | A5 路径拒绝该组合 | 负例从 Wrapper 进入，验证拒绝原因。 |
| 输入 tensor 非空，有效 query 或 key 的最大长度为 0 | 初始化路径 | 核对输出初始化以及计算主流水的 task 数。 |

为本次任务记录 `branch_id`、公开条件、host guard/key、kernel 符号、数据流、DSL 入口和代表用例。源码可达性分 `reachable`、`rejected`、`unreachable`（存在模板但该 host 不会选）。另外记录预测支持度。完整可运行的分支记 `supported`，计时有缺口但图和工作量可信的记 `partial`，缺少必要输入或无法构造可信图的记 `unsupported` 并给出原因。

## 把 kernel 翻译成建模清单

先为正常核和尾核各走一遍源码。按外层任务、内层 tile、首次初始化、重复主体、最后写回依次列出调用，注明条件、重复次数和数据去向。相邻 tile 共用同一输入、缓冲轮换或结果跨核归并时，把这些关系画在同一张表里。

| 要推导的量 | 如何核对 |
| --- | --- |
| 每个核做多少工作 | 从 host 的分核范围算出各核首尾下标，检查各区间并集及是否允许重叠。从父块有效长度推导子块数和尾块有效长度。对归约列出局部累积、跨块合并和写回。 |
| 每一段如何计费 | 记录源/目的层级与切片、元素宽度、指令对齐和实际次数。分别算有效载荷、每条指令搬运的字节、分配容量。检查搬入一次消费多次、重复搬运、padding 和中间写回。 |
| 每个物理核能否放下所有缓冲 | 按核和存储层分别列出输入、输出、临时区及多缓冲各槽的分配字节和生存期，计入对齐及异步读写完成前仍被占用的空间。将同一时刻存活的不同分配求和，取峰值，与目标 SoC 的可用容量对照。同一物理分配的多个 view 只计一次。 |
| 哪些阶段必须互等 | 对每块共享数据列出生产者、全部读者、物理存储、槽深和最后一次使用。按源程序判断能否预取下一块、谁允许覆盖旧槽，再用事件核对槽位复用时机。[两个 BMM 共用一份 L1 tile](dsl_modeling_examples.md#两个-bmm-共用一份-l1-tile) |
| Vector 实际做哪些计算 | 对每个 VF 或公开 API 展开记录行数、每次处理量、尾部 mask、归约层级及动态调用数。需要核对编译合并或解释 VF 周期时使用 [VF 专项](vf_semantic_alignment.md)。 |

例如 `row_relu` 在同一 AIV 上同时使用 FP16 的 `x_ub` 和 `y_ub`。取 `ROWS=1, WIDTH=TILE`，仅这两块 UB 的峰值就是 `2 × TILE × 2 B`。`TILE=63488` 时合计 248 KiB，恰好等于 950PR_9579 的标称容量。TileSim 记录的早期运行环境曾报告 216 KiB 可用 UB。验收 tiling 时核对当前环境的可用量，不能将标称容量或历史可用量直接当作分配预算。`TILE=65536` 时合计 256 KiB，已超出标称容量 8 KiB，即使仿真给出了时延，也应报告该 tiling 超限。[ReLU 缓冲定义](dsl_modeling_examples.md#逐行-relu-的任务划分与尾块) · [950PR_9579 硬件配置](../../../../../../src/msopmodeling/_internal/core/config/arc_config/950PR_9579/950PR_9579.yaml)

对每个源码调用点记录完整 API、overload/template、元素数、dtype、src/dst 和 attrs。源码直接调用的公开 API，以及本地 helper 按循环与条件展开后执行的每条公开 API，都要保留对应的 TileOpCode、overload 和参数。用代表分支的实际成本请求核对目标架构命中的 handler、suite、版本和状态。[TileOp registry](../../../../../../src/msopmodeling/_internal/core/backend/tile_op_costmodel/tile_op_registry.py)

| 源码中看到的行为 | 模型中落在哪里 |
| --- | --- |
| 已覆盖的 Ascend C 公开 API，例如 DataCopyPad、LoadData、Fixpipe | 用对应的 `T.compute.<api>`。例如源码调用 `DataCopyPad`，验收时须看到 `TileOpCode.DATA_COPY_PAD` 命中 Ascend C 的 DataCopyPad handler。通用 `COPY` 即使字节数相同也不能用于该调用的验收。 |
| 调用多个公开 API 的本地 helper | 按实际循环、条件和顺序展开，映射标 `expanded`，保留每条调用的操作数和计费范围。 |
| 显式 Reg/MicroAPI 指令 | 在对应的 AIV/MIX task 内用 VF 表达操作数、循环、屏障和可见的 UB 读写。按 [VF 展开清单](vf_semantic_alignment.md#从源码生成-vf-dsl)核对 [VInst](../../../../../../src/msopmodeling/_internal/core/common/vinst.py) 和实际后端支持的 form。 |
| 普通数据移动、共享缓冲和同步 | 普通搬运用 `T.copy`，共享缓冲按真实层级建模，依赖按实际读写建模。分别核对搬运与同步事件。 |
| 目标架构缺少必需的 API、overload 或可计时的 handler | 向开发者报告具体调用、受影响分支、漏计的工作和次数。图与工作量仍可信时标 `partial`，缺少必要输入或无法构造可信图时标 `unsupported`。临时替代需明确获准并标 `substitute`。涉及公共能力时，说明当前接口无法表达的部分及所需改动。 |

其余可用现有接口表达的分支可继续建模。将算子专属的 tiling、数据流和输入校验留在算子目录。若需扩展公共 DSL、MIR、verifier、枚举、调度或 registry，先说明受影响的调用方、默认行为和验证方法，遵守当前任务约定的改动范围。新增公共 API 时逐层核对 [DSL 降级](../../../../../../src/msopmodeling/_internal/core/frontend/dsl/ast_to_mir.py)、[MIR 定义](../../../../../../src/msopmodeling/_internal/core/frontend/ir/mir/op_defs.py)、[Ascend C handler](../../../../../../src/msopmodeling/_internal/core/backend/tile_op_costmodel/ascend_c_api) 和分派结果，补充相应的公共层测试。

### 稀疏与分页访问

按真实运行时索引、页表、有效长度和 batch 偏移还原物理行。连续布局用分配偏移，packed 布局用长度前缀，分页布局的物理行是 `block_table[b][pos // block_size] * block_size + pos % block_size`。不同 tensor 各有自己的 allocation。formal shape 仅提供容量。缺少实际索引时记录缺口，按算子的输入契约处理预测或缓存估计。

固定 shape 和 tiling，按源码对索引的使用方式设计用例。

- 索引或页表只改变物理地址时，选择 DMA 指令数和参数相同的两组输入，比较实际物理区间，同时核对有效载荷与重复读取次数。
- 源码按物理行距决定能否合并搬运时，对两组输入分别断言指令数、每条的 `block_count`、有效字节和实际区间。例如对按行距合并 DMA 的 SparseFlashAttention 源码分支，可设计如下对照。固定 `layout_kv="BSND", s1=1, s2=20, actual_kv_lengths=[20], valid_sparse_count=4`。索引为 `[7,19,7,19]` 时，`key_cache` 有两条 `block_count=2` 的 DMA，每条 2048 B，各读第 7、19 行。改为 `[7,7,7,7]` 时应拆成四条 `block_count=1` 的 DMA，每条读第 7 行的 1024 B。两次总有效载荷都是 4096 B，区间统计应保留同一行多次读取的次数。这是从合并规则推导的示例，须先确认目标版本实际使用了该规则。可参照[物理区间依赖测试](../../../../../../tests/ut/core/backend/evaluation/test_physical_memory_dependencies.py)和[访存步长及有效字节测试](../../../../../../tests/ut/core/backend/evaluation/test_l2_sdcm.py)核对区间与重复访问。

## 接入 Wrapper

1. 在 `src/msopmodeling/_internal/ops/eng/a5/<op>/operator.py` 实现公开输入校验，沿用该算子的 formal 和 `input_dict` 契约。对可选输出、实际长度和不兼容 layout 分别校验，再归一化两种入口。把 host 的分块与分核公式放在该算子的 tiling 实现中。把 `@T.prim_func` 和辅助符号放到同目录的 `dsl.py`。[算子目录约定](../../../../../../src/msopmodeling/_internal/ops/README.md)
2. 用 `_dynamic_shape_assign()` 将 tiling 结果绑定到 DSL 声明的符号。逐项核对整数、布尔分支和 dtype 的实际类型。例如 Wrapper 返回 `DType` 枚举时，可同时绑定由枚举计算的 `IS_FP16`。用真实 formal 输入覆盖两种 dtype，避免字符串环境中的单测掩盖错误分派。[输入绑定与分支选择](../../../../../../src/msopmodeling/_internal/ops/eng/a5/add_rms_norm/operator.py)
3. 由 `operator_dsl` 选择正常、退化或数据流不同的入口。有明确原生分核要求时，用 `core_mapping` 将 task 索引映射到核、CV group 与 lane，核对尾组。
4. Ascend C Wrapper 的 `costmodel_selection` 必须显式设为 `CostModelSelection(suite=CostModelSuite.ASCEND_C_API, fallback_suite=None)`。从 `op.run()` 验收直接调用和 helper 展开两种路径。对已知不匹配的调用，用例应能观察到拒绝或未计时的诊断，并按上表记录支持范围。[工程执行入口](../../../../../../src/msopmodeling/_internal/core/pipeline/tilesim_eng/eng_operator.py)
5. 仅面向 A5 的实现用 `@op_registry.register(OpType.X, BackendType.ENG, arch_families=(ArchFamily.A5,))` 注册，将 `X` 替换为当前算子枚举。在算子目录的 `__init__.py` 导出实现类，供自动发现。省略 `arch_families` 会注册到所有架构，同一架构、后端和算子不能重复注册。固定 case 的测试类可直接构造，保留已有通用算子的注册。[分架构注册](../../../../../../src/msopmodeling/_internal/core/common/op_registry.py) · [独立 Wrapper 示例](../../../../../../tests/ut/core/pipeline/test_a5_operator_modeling.py)。用真实入口核对选择结果，再按[测试与性能对比](validation.md)验证。
