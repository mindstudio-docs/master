# 算子性能建模工具使用指南

<br>

## 1. 简介

**msOpModeling** 是昇腾 NPU 算子性能建模工具，无需真实硬件即可预测算子时延。支持两种建模模式：

| 模式 | CLI 参数 | 适用场景 | 说明 |
|------|-------------------|----------|------|
| 理论极限 | `theo` | 快速评估算子计算/访存上限 | 基于 Roofline 模型，忽略流水/同步开销，给出性能理论上限 |
| 工程可达 | `eng` | 贴近真实上板性能的精细预测 | Tile 级仿真，考虑 tiling、流水线排布、缓存命中，预测最优 tiling 下的真实时延 |

> **选哪种模式？**
> - 快速筛查瓶颈算子、评估设计方案 → `theo`
> - 指导 tiling 调优、验证优化效果 → `eng`

---

## 2. 环境要求

- Python ≥ 3.10

---

## 3. 安装

当前最新版本为预发布版本（如 `26.3.0b1`），请使用 `--pre` 安装最新预发布版本；不使用 `--pre` 时 pip 会跳过预发布版本并安装旧版。详情参见 [《msOpModeling 安装指南》](../install_guide/msopmodeling_install_guide.md)。

```shell
pip install --pre msopmodeling -i https://mirrors.aliyun.com/pypi/simple/
```

安装后验证：

```shell
msopmodeling --help
msopmodeling --version
msopmodeling -V
```

> `-v` 表示 `--verbose`，查看版本请使用 `msopmodeling -V` 或 `--version`。

两个版本参数输出相同的工具版本、Git 提交 ID、版权、许可证、UTC 时间和项目仓库地址。
wheel 安装后显示构建时记录的提交 ID 和时间；可编辑安装显示当前源码提交 ID 和最近一次
`pip install -e .` 时记录的时间。该时间不会随源码修改或再次运行命令而改变。
直接运行未经安装的源码时，时间显示为 `Not recorded (source checkout)`。

---

## 4. 准备输入文件

`-i` 根据文件内容自动识别输入格式，不依赖文件名或扩展名。支持以下输入：

| 输入格式 | 识别内容 | 支持模式 | 芯片配置 |
|------|------|------|------|
| JSON 数组 | 每个元素描述一个待预测的算子 | `theo`、`eng` | 指定 `-s`，或由每个元素提供 `target` |
| profiler `op_summary` CSV | 包含 `Op Name`、`OP Type` 列的表头 | 仅 `theo` | 必须指定 `-s` |
| profiler `kernel_details` CSV | 包含 `Name`、`Type`、`Accelerator Core` 列的表头 | 仅 `theo` | 必须指定 `-s` |

以下第 4.1 至 4.3 节说明 JSON 输入；CSV 输入见第 4.4 节。

**请只使用可信的 JSON 和算子文件。** 在 `theo` 模式下，若 `op_name` 指向 `.py` 文件，工具会在当前 Python 进程中执行该文件，包括模块顶层代码。使用前请检查 JSON 中的路径和对应的代码。profiler CSV 只查找内置算子。

**JSON 重复预测加速：** 同一次 JSON 批量预测中，完整建模配置相同的项只执行一次建模，后续项使用首次成功结果。缓存键包含建模模式、输入输出形状与精度、硬件目标与核数、布局、`input_dict` 及 `extra_param` 等全部配置。配置顶层字段的排列顺序不影响缓存命中。内置算子的对象字段按名称排序。自定义 PyTorch 算子的 `get_inputs` 和关键字参数可以读取字段顺序，因此 `input_dict`、`extra_param` 及其嵌套对象保留原顺序，其他对象字段按名称排序。候选列表等数组始终保留原顺序。配置不得同时包含大小写归一化后重名的字段，例如同一对象中的 `ROW` 和 `row`。每项使用独立的 `<op_name>_<index>` 结果键，`eng` 的交付件目录与对应结果键同名。失败不缓存，`eng` 交付件快照不完整或读取失败时不启用该项缓存；回放写入失败只记录当前项错误。缓存仅在当前批次内存中有效，不跨批次共享拟合状态，也不改变独立 API 调用的行为。

GEMM 等模型包含随机搜索，重复配置共享首次成功搜索结果；跳过重复搜索可能改变后续不同配置的随机搜索轨迹，因此不保证与未缓存时的逐项结果完全一致。`eng` 的 `trace.json` 和性能 CSV 同样回放首次预测的内容，不重新执行仿真。此优化不改变模型公式、搜索参数或仿真逻辑；缓存占用的内存随不同成功配置及其交付件总大小增长。

### 4.1 公共字段说明

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `op_name` | string | 是 | 内置算子名称，如 `"MatMul"`、`"Add"`。在 `theo` 模式下也可填写本地 PyTorch 文件路径，如 `"./kernels/my_add.py"`。相对路径以输入 JSON 所在目录为准。 |
| `input_shapes` | list[list[int]] | 是* | 各输入 Tensor 的形状，如 `[[2048, 512], [512, 1024]]` |
| `output_shapes` | list[list[int]] | 是* | 各输出 Tensor 的形状 |
| `input_precision` | list[string] | 是 | 各输入 Tensor 的数据类型，如 `["FLOAT16", "FLOAT16"]` |
| `output_precision` | list[string] | 是 | 各输出 Tensor 的数据类型 |
| `target` | object | 未指定 `-s` 时必填 | 硬件目标，可在其中指定 `aic_core_num` 和 `aiv_core_num`，默认使用芯片最大核数 |

理论模式指定核数时，AIC 和 AIV 核数应符合芯片的核数比例。

核数必须为正整数。超过芯片对应规格时，工具在 stdout 告警并按芯片上限计算；仅有告警不会导致退出失败。使用 shape/precision 字段时，输入与输出分别检查，每个张量必须有一项对应的精度。

`theo` 模式的 FlashAttention 仅接受二维张量。Q、K、V 和输出的形状依次为 `[S1, D1]`、`[S2, D1]`、`[S2, D2]` 和 `[S1, D2]`。JSON 或 profiler CSV 中维数不符的记录会返回 `ModelConstraint`，其余记录继续预测。

**支持的数据类型：** `FLOAT`、`FLOAT16`、`BF16`、`INT8`、`INT32`、`INT64`

**支持的芯片系列（用于 `-s` 参数）：**

`-s` 的可选型号可通过 `msopmodeling -h` 查看。`eng` 读取 `arc_config/<soc>/<soc>.yaml`，`theo` 读取 `arc_config/<soc>/theo/arch.yaml`。同一型号可能只提供工程配置。缺少所选模式的配置时，JSON 在对应结果中记录 `InvalidHardware`。Profiler CSV 共用一个芯片，缺少理论配置会在逐行预测前报出型号和缺失路径，返回 `1`。当前支持以下系列：

| 系列 |
|------|
| A2 |
| A5 |

如需使用 A3 系列，请使用 A2 当前支持的型号。

CSV 预测必须通过 `-s` 指定芯片。JSON 预测可以用 `-s` 为整批算子指定芯片，也可以省略 `-s`，在每个算子的顶层提供 `target`。两种方式不能同时使用。

- 选择内建芯片时，可写 `"target": {"type": "builtin", "arch": "950PR_9579"}`。
- 使用自定义 YAML 时，可写 `"target": {"type": "custom", "config_path": "./chip.yaml"}`。相对路径以输入 JSON 所在目录为准。
- 核数可在 `target` 中指定，例如 `"target": {"type": "builtin", "arch": "950DT_9582", "aic_core_num": 2, "aiv_core_num": 4}`。省略时使用芯片配置中的核数。

工具按硬件配置的 `arch_family` 和当前建模模式检查算子支持范围，不支持的项记录错误，后续项继续执行。可先使用第 5.1 节的命令查询清单。


### 4.2 示例一：理论极限模式（Add 算子）

将如下内容保存为 `input_theo.json`：

```json
[
  {
    "op_name": "Add",
    "input_shapes": [[2048, 2048], [2048, 2048]],
    "output_shapes": [[2048, 2048]],
    "input_precision": ["FLOAT16", "FLOAT16"],
    "output_precision": ["FLOAT16"]
  }
]
```

### 4.3 示例二：工程可达模式（MatMul 算子）

将如下内容保存为 `input_eng.json`：

```json
[
  {
    "op_name": "MatMul",
    "input_shapes": [[2048, 512], [512, 1024]],
    "output_shapes": [[2048, 1024]],
    "input_precision": ["FLOAT16", "FLOAT16"],
    "output_precision": ["FLOAT32"],
    "extra_param": {
      "tuning_candidates": [
        {"tm": 128, "tn": 256, "tk1": 256, "tk0": 64}
      ]
    }
  }
]
```

> `extra_param.tuning_candidates` 仅用于支持显式 tiling 的工程模型。省略时使用模型默认策略；显式提供时必须是非空数组，每项是非空对象，字段名不区分大小写，同一项内不得重复。工具会校验并逐个仿真有效候选，按 kernel 主体时延（不含启动开销）取最小者；时延并列时保留输入顺序中靠前的候选。字段/取值/受限组合校验失败，或与默认 tiling 合并后有效配置超容量、约束不满足的候选会被跳过，并输出 `WARNING` 日志；所有候选都被跳过时该算子报 `InvalidTiling`。仅当候选数量大于 2 时输出 `tiling_info.tiling_search`，包含候选总数、参与仿真数、选中索引/候选以及逐候选状态、原因和主体时延；其他情况不输出 `tiling_info` 字段。可用 `-v` 查看候选校验与选择过程。

| 工程模型 | 支持的候选字段 |
| --- | --- |
| MatMul（A2/A3） | `tm`、`tn`、`tk1`、`tk0`；校验 K 分块关系和有效分块的芯片缓存容量 |
| CausalConv1d（A2/A3，`Conv2D`） | `tb`、`tl` |
| FlashAttention（eng，A2/A3） | `block_m`、`kv_tile`、`pipe_cap`、`bmm2_base_k` |
| SparseFlashAttention（A5） | `layout_query`、`layout_kv`、`valid_sparse_count`、`sparse_mode`、`sparse_block_size`、`return_softmax_lse`、`attention_mode`、`flash_decode`、`pipe_cap`、`scale_value`；使用 shape/precision 输入时可传候选，使用 `input_dict` 时直接传对应属性。不支持非零稀疏列表起始偏移 |

### 4.4 profiler CSV 输入

可直接传入 `op_summary` 或 `kernel_details` CSV，无需先转换为 JSON。两者都仅支持理论极限模式 `theo`，不支持 CSV 工程可达模式 `eng`，且必须通过 `-s` 指定 SoC。即使文件改名或使用其他扩展名，也仍按内容识别。

**形状单元格规则：**

- 分号 `;` 分隔不同 Tensor，逗号 `,` 分隔同一 Tensor 的维度。例如 `2048,512;512,1024` 表示 `[[2048, 512], [512, 1024]]`。
- 空的 Tensor 片段表示标量 `[]`，必须保留其位置，不能删除空片段。例如 `;2048,512;` 表示 `[[], [2048, 512], []]`，单个空形状单元格表示一个标量 Tensor。
- `N/A` 是无效形状值，不能按空标量处理；该行会记录错误。
- 形状单元格含逗号时，应保留 CSV 的字段引号，避免将维度逗号误解析为列分隔符。

**建模边界：**

- 使用所选 SoC 的最大核数，不将 profiler 的 `Block Num` 映射为物理核数。
- 使用模型已有的默认属性，不从 CSV 推断算子属性；`ND` 仅是格式信息，不能据此推断 attention 所需的语义布局。
- 模型要求的必需属性若缺失且没有默认值，该行预测失败，不会中断其他行。
- 默认属性不保证恢复原算子的真实语义。例如 ReduceSum 默认归约最后一轴，不能据此认定原算子也沿最后一轴归约。若需明确指定属性，应使用包含完整算子配置的 JSON 输入。

**重复记录加速：** 同一次 CSV theo 预测中，完整建模配置相同的记录只执行一次建模，后续记录使用首次成功结果。每行使用独立的 `<op_name>_<index>` 结果键和 `source`。失败记录不缓存；缓存不跨批次保留。JSON 的 theo/eng 缓存见本节开头；CSV 仅支持 theo。GEMM 等模型包含随机搜索，相同配置共享首次成功搜索结果；跳过重复搜索可能改变后续不同配置的随机搜索轨迹，因此逐行结果可能与逐行独立搜索不同。此优化不补全缺失属性，也不改变模型公式或搜索参数。

---

## 5. 运行

以下示例中的 `<soc-type>` 请替换为实际支持的 SoC 型号，可用值可通过 `msopmodeling -h` 查看。

```shell
# 理论极限模式，结果写入 msopmodeling_output_{time}/
msopmodeling theo -i input_theo.json -s <soc-type>

# 工程可达模式，结果写入 result_dir/
msopmodeling eng -i input_eng.json -s <soc-type> -o result_dir

# profiler op_summary CSV，仅支持 theo，必须指定 -s
msopmodeling theo -i op_summary.csv -s <soc-type> -o result_op_summary

# profiler kernel_details CSV，仅支持 theo，必须指定 -s
msopmodeling theo -i kernel_details.csv -s <soc-type> -o result_kernel_details
```

**完整参数说明：**

| 参数 | 必填 | 说明 |
|------|----|------|
| `theo` / `eng` | 是  | 指定整个批次的建模模式 |
| `list` | 否  | 指定时查询算子清单；省略时执行性能预测 |
| `-i / --input` | 预测时必填 | 输入文件路径，按内容识别 JSON 数组、`op_summary` CSV 或 `kernel_details` CSV，与文件名无关；CSV 仅支持 `theo`；`list` 不接受此参数 |
| `-o / --output` | 否  | 输出目录；`theo` 只写入 `result.json`，`eng` 还会写入与结果键同名的交付件目录；默认在当前工作目录下使用 `msopmodeling_output_{time}`，`time` 为本地时间 `YYYYMMDDHHMMSS`；不存在时自动创建，已存在时直接复用；`list` 不接受此参数 |
| `-s / --soc-type` | 清单查询、CSV 预测时必填 | 可选值可通过 `msopmodeling -h` 查看；JSON 预测时可由每个算子提供 `target`，不能同时指定 `-s` |
| `-v / --verbose` | 否  | 将日志级别从默认 INFO 调为 DEBUG；日志格式为 `YYYY-MM-DD HH:MM:SS [级别] 消息`。ERROR 及以上写 stderr，其余级别写 stdout；`list` 和版本信息同样写 stdout |
| `-h / --help` | 否  | 显示帮助信息并退出 |
| `-V / --version` | 否  | 显示版本和构建信息并退出（全局命令可用） |

THEO 支持通过 Python 接口直接评估 PyTorch 参考实现。传入算子函数和样例张量即可预测理论极限时延，详见 [PyTorch 算子理论极限预测](pytorch_roofline.md)。THEO 的 Tile DSL 和 Triton TTIR 输入已弃用。

### 5.1 查看算子清单

```shell
msopmodeling theo list -s <soc-type>
msopmodeling eng  list -s <soc-type>
```

输出顺序固定为 `Backend`、`SoC`、`Arch family` 和 `Operators`，算子别名跟在主名称后方的圆括号中。同一算子在 `theo`、`eng` 模式下的支持范围可能不同。`list` 不接受 `-i`、`-o`，不执行预测、不写输出文件，`-s` 必填。

### 5.2 用同一组输入评估内置算子和自定义算子

将下面的内容保存为 `cases.json`。两条记录使用相同的 FP16 输入，第一条通过 `op_name` 选择内置 Add，第二条选择自定义 PyTorch 实现。

```json
[
  {
    "op_name": "Add",
    "input_shapes": [[64, 64], [64, 64]],
    "input_precision": ["FLOAT16", "FLOAT16"],
    "output_shapes": [[64, 64]],
    "output_precision": ["FLOAT16"]
  },
  {
    "op_name": "./my_add.py",
    "input_shapes": [[64, 64], [64, 64]],
    "input_precision": ["FLOAT16", "FLOAT16"],
    "output_shapes": [[64, 64]],
    "output_precision": ["FLOAT16"]
  }
]
```

在 `cases.json` 所在目录将自定义实现保存为 `my_add.py`。运行示例需要安装 PyTorch（`python -m pip install torch`）。

```python
def forward(x, y):
    return x + y
```

在该目录执行一次批量预测。

```shell
msopmodeling theo -i cases.json -s 910B1 -o out
```

在 `out/result.json` 中查看 `Add_0` 和 `my_add_0`。两项的 `latency`、`kernel_body_latency` 和 `memory_traffic` 应相同。自定义算子的结果名称取自文件名去掉 `.py` 后的部分。同名结果按输入顺序编号，缓存按文件路径和建模配置区分。

若需传入构造参数或自定义样例张量，请参见 [PyTorch 文件的入口与参数](pytorch_roofline.md#命令行加载-pytorch-文件)。

---

## 6. 查看输出结果

`theo` 理论建模只输出 `result.json`，不生成其他交付件：

```text
result_dir/
└── result.json          # 所有算子的预测结果
```

执行 `theo` 命令时，若某条请求在 `output_options` 中开启任一导出开关或指定非 `null` 的 `output_dir`，该条请求会返回 `InvalidConfig`，其他条目继续预测。要指定结果目录，请使用 `-o`。

`eng` 工程建模默认在 `result.json` 之外导出 `trace.json` 和性能 CSV。指定顶层 `output_options` 或 IR 的 `extra_param.output` 时，仅导出所选文件，两处不能同时指定。导出文件始终写入与结果键同名的算子目录。序号按同名算子独立从 0 递增，例如依次输入 Add、MatMul、Add，对应 `Add_0/`、`MatMul_0/`、`Add_1/`。

输出策略中的开关须用 JSON 布尔值 `true` 或 `false`，其中 `collect_pipe_utilization` 还允许 `null`。例如 `"output_options": {"export_event_trace": true}` 只启用事件导出。策略中的 `output_dir` 无法覆盖命令行输出目录。

```text
result_dir/
├── result.json          # 所有算子的预测结果
├── Add_0/
│   ├── trace.json
│   └── PipeUtilization.csv
└── MatMul_0/
    └── ...
```

算子的 `op_type`、`aic_core_num`、`aiv_core_num`、`architecture` 和 `clock_freq_mhz` 直接写入 `result.json`。其中 `clock_freq_mhz` 为建模配置频率（MHz），不是硬件实测频率。

`PipeUtilization.csv` 按 AIC 核或 AIV lane 汇总所有流水的仿真事件区间，重叠时间只计一次。`idle_time(us)` 是首个事件开始到最后一个事件结束之间的空闲时长；`utilization` 是忙碌区间并集时长除以 kernel 主体时延（不含启动开销），范围为 0 到 1。这两列与单流水的耗时和占比口径不同。

不适用于该核类型或未记录数据的单元格填 `NA`；实际统计值为零时仍输出数值零。

`aic_mte3_active_bw(GB/s)`、`aic_fixpipe_active_bw(GB/s)`、`aiv_mte2_active_bw(GB/s)` 和 `aiv_mte3_active_bw(GB/s)` 是按核、按流水估算的活跃带宽，对应的建模路径分别为 `L1 → GM`、`L0C → GM/L1`、`GM → UB` 和 `UB → GM`。用归属到该流水的搬运字节数除以该流水的忙碌时间，并沿用 msopprof 以 1024³ 字节换算的口径。字节数无法完整归属或忙碌时间为零时填 `NA`。

主结果包含 `memory_traffic` 访存汇总，事件时序可在 `trace.json` 中查看。`trace.json` 为 Chrome Trace Event 格式，`ts` / `dur` 固定以微秒为单位（`metadata.time_unit` 标注为 `us`），`displayTimeUnit` 设为 `ns`，因此在 `chrome://tracing` 或 Perfetto 中时间轴与时延按纳秒精度展示。

> 输出目录不存在时会自动创建；已存在时直接复用，仅覆盖本次生成的同名文件，不迁移或清理旧交付件。查看新版完整输出时可指定新目录。

`result.json` 的结构如下（以 MatMul 工程模式为例）：

```json
{
  "MatMul_0": {
    "op_name": "MatMul",
    "latency": "28.412483963206427μs",
    "kernel_body_latency": "26.452483963206426μs",
    "kernel_launch_overhead": "1.96μs",
    "component_latency": {
      "CUBE": "6.53837837837838μs",
      "MTE1": "4.509203384277561μs",
      "MTE2": "22.121258149602827μs",
      "FIXPIPE": "2.939320530631625μs",
      "VEC": "0.0μs",
      "MTE2_AIV": "0.0μs",
      "MTE3": "0.0μs",
      "MTE3_AIC": "0.0μs"
    },
    "active_core_num": {
      "CUBE": 24,
      "MTE1": 24,
      "MTE2": 24,
      "FIXPIPE": 24,
      "VEC": 0,
      "MTE2_AIV": 0,
      "MTE3": 0,
      "MTE3_AIC": 0
    },
    "cube_utilization_rate": 0.2471744576982946,
    "vec_utilization_rate": 0.0,
    "memory_traffic": {
      "GM_2_L1": "25165824B",
      "L1_2_L0A": "8388608B",
      "L1_2_L0B": "16777216B",
      "L0C_2_GM": "8388608B"
    },
    "optimization_hints": [
      {"算子性能影响表征": "访存", "根因": "访存流水主导", "瓶颈定位结果": "计算占比 24.72%，访存占比 83.63%"}
    ],
    "op_type": "AIC",
    "aic_core_num": 24,
    "aiv_core_num": 48,
    "architecture": "<soc-type>",
    "clock_freq_mhz": 1850
  }
}
```

输出 JSON 中每个键为 `<op_name>_<index>`，对应 JSON 输入数组中的一个算子，或 CSV 中的一条数据行。`index` 针对相同 `op_name` 独立计数，从 0 开始递增；不同 `op_name` 各自从 0 开始。例如 `Add`、`MatMul`、`Add` 会得到 `Add_0`、`MatMul_0`、`Add_1`。CSV 表头不计入编号，不支持、无效或预测失败的行同样占用对应 `op_name` 的编号，后续行不会因此重新编号。

### 6.1 CSV 结果与错误处理

JSON 和 CSV 失败项均保留 `error`（可读原因）和 `error_type`（机器可读分类），不含预测时延或异常栈。CSV 的成功和失败行另有 `source`，失败行还有用于汇总的 `error_kind`。

| 字段 | 说明 |
|------|------|
| `source` | CSV 来源对象，成功行和失败行均包含此字段 |
| `source.record_index` | CSV 数据记录的顺序索引，从 0 开始，不含表头 |
| `source.line_number` | 解析器记录的 CSV 文件行号，从 1 开始，计入表头 |
| `source.name` | CSV 中的算子实例名称，取自 `Op Name` 或 `Name` 列 |
| `source.op_type` | CSV 中的算子类型，取自 `OP Type` 或 `Type` 列，不是结果的核类型 |
| `source.task_id` | CSV 的 `Task ID`，以字符串保留；未提供时为空字符串 |
| `source.stream_id` | CSV 的 `Stream ID`，以字符串保留；未提供时为空字符串 |
| `error` | 不支持、输入无效或预测失败的具体原因 |
| `error_kind` | CSV 错误类别：`unsupported`（不支持）、`invalid_input`（输入无效）、`prediction_failed`（预测失败） |
| `error_type` | 错误类型，例如 `InvalidConfig`、`InvalidHardware`、`InvalidShape`、`InvalidPrecision`、`UnsupportedOperator` 或 `ModelConstraint` |

不支持的算子、无效形状、缺少必需属性和预测失败等行级问题均不会中断后续行。所有行处理结束后，终端按错误类别分组汇总错误，便于集中排查；成功结果和错误记录都会写入 `result.json`。

JSON 或 CSV 存在单项失败时，工具先保存成功与失败记录，再返回 `1`。文件无法读取、输入格式无法识别等批次级错误也返回 `1`。全局 `-s` 的值不受支持、未知选项、缺少选项值等命令行用法错误返回 `2`。芯片选择、输出目录和批次汇总等运行信息以 INFO 写入 stdout，ERROR 及以上写入 stderr。`warnings` 按建模工具实际发出的 WARNING 条数计算（同一算子的 AIC、AIV 均超限计两条）。输入校验和 tiling 校验错误不打印栈。对带底层异常的预测失败及未预期的内部错误，只有 `-v` 才在 stdout 输出调试栈。

### 6.2 theo 结果字段

以下字段均指 `result.json` 中某个 `<op_name>_<index>` 对应的对象。时延以字符串表示并附带 `μs`，例如 `"8.56μs"`；`memory_traffic` 的字节数以字符串表示并附带 `B`，其余字节字段为 JSON 数值。

#### 顶层字段

| 字段 | 含义 |
|------|------|
| `op_name` | 内置算子保留输入名称的原拼写和别名，工程交付件使用同名。自定义算子使用文件名去掉 `.py` 后的部分。 |
| `latency` | 算子总预测时延。`eng` 等于 `kernel_body_latency` 加 `kernel_launch_overhead`；理论建模不估算 kernel 启动开销，等于 `kernel_body_latency` |
| `cube_flops` | THEO 逻辑图中 Cube 计算的语义浮点操作数；AIC / MIX 算子输出在 `memory_traffic` 之前，纯 Vector（AIV）算子不输出该字段 |
| `kernel_body_latency` | kernel 主体预测时延，不含启动开销；理论建模中等于 `latency` |
| `kernel_launch_overhead` | 模型估算的 kernel 启动开销；仅 `eng` 输出，理论建模不估算该字段 |
| `component_latency` | 各计算和搬运流水的估时。`eng` 为各核忙碌时间之和按实际使用该流水的核数折算后的每核平均值，与 `active_core_num` 配套；`theo` 为流水的墙钟估时，可直接与 `latency` 比较 |
| `active_core_num` | `eng` 每个流水实际使用到的 AIC 核数或 AIV lane 数，键与 `component_latency` 一致；`0` 表示该流水没有事件或未记录核绑定，此时 `component_latency` 保留累计值。`theo` 不输出 |
| `cube_utilization_rate` | `eng`：各 AIC 核的 Cube 流水忙碌时间之和 ÷（配置的 AIC 核数 × kernel 主体时延）；`theo`：`component_latency.CUBE / latency` |
| `vec_utilization_rate` | `eng`：各 AIV lane 的 Vector 流水忙碌时间之和 ÷（配置的 AIV lane 数 × kernel 主体时延）；`theo`：`component_latency.VEC / latency` |
| `memory_traffic` | 按存储路径汇总的搬运字节数，键采用 `<源存储>_2_<目标存储>`，例如 `"L2_2_UB": "4194304B"`。字节数以字符串输出并在尾部追加 `B`。`theo` 将中间结果的 L2 写回记为 `*_2_L2`，最终输出写回记为 `*_2_GM`。最终输出在同一计算图中仍可命中 L2，无需另计一次 L2 写回 |
| `optimization_hints` | 性能优化提示列表。每项包含 `算子性能影响表征`（访存/计算）、`根因` 和 `瓶颈定位结果`；theo 与 eng 都输出，theo 至少包含一条计算/访存占比的瓶颈提示，eng 额外输出小包搬运提示 |
| `op_type` | 整个算子的核类型：`AIC` 为 Cube，`AIV` 为 Vector，`MIX` 表示两者都有。无法判定时省略；有顶层签名时位于 `inputs` 前 |
| `aic_core_num`、`aiv_core_num` | `eng` 结果中配置的 AIC / AIV 核数；`theo` 不输出，核数见各 tileop 的 `core_num` |
| `architecture` | `eng` 结果中的芯片型号 |
| `clock_freq_mhz` | `eng` 结果中的建模配置频率（MHz），不是硬件实测频率 |
| `inputs`、`outputs` | 公开签名的输入、输出张量列表，目前由 Add、MatMul 和 FlashAttention 提供 |
| `theoretical_analysis` | 逐 tileop 的理论建模明细列表，不表示实际启动了多个 kernel |
| `source` | 仅 CSV 输入提供，详见 [CSV 结果与错误处理](#61-csv-结果与错误处理) |

#### Kernel 启动开销

工程模型按 kernel 来源选取芯片配置中 `kernel_launch_overhead` 下的系数。TTIR 使用 `triton`。HiVM 输入可通过 `extra_param.kernel_launch_profile` 声明来源，例如 `"triton"`、`"tilelang"` 或 `"ascendc"`。未声明时使用 `others`，若芯片未提供该项则启动开销为 0。显式指定未知来源或没有对应标定的来源会报错。自定义芯片可按来源配置固定开销 `fixed_us` 和每个 block 的开销 `per_block_us`，单位均为微秒。

#### 流水时延

`eng` 的分量是每核平均忙碌时间，按 `active_core_num` 折算，因此不会超过 `kernel_body_latency`；各核累计值本身由 `PipeUtilization.csv` 按核给出。`theo` 的分量是墙钟估时。

| `component_latency` 子字段 | 含义 |
|----------------------------|------|
| `CUBE` | AIC 的 Cube 计算流水估时 |
| `MTE1` | AIC 核内从 L1 到 L0 的搬运流水估时；当前 `theo` Roofline 不单独计入此项，结果可为 `"0.0μs"` |
| `MTE2` | AIC 侧输入搬运流水估时；例如 GEMM 模型汇总 `GM → L2` 和 `L2 → L1` 的搬运代价 |
| `FIXPIPE` | AIC 侧结果处理与写回流水估时；当前 `theo` 中包括最终输出的 `L0C → GM` 写回和中间结果的 `L0C → L2` 写回 |
| `VEC` | AIV 向量计算流水估时，包含分核后的计算代价 |
| `MTE2_AIV` | AIV 侧输入搬运流水估时，例如 `GM → UB` 或 `L2 → UB` |
| `MTE3` | AIV 侧结果写回流水估时；当前 `theo` 中最终输出按 `UB → GM` 计价，中间结果按 `UB → L2` 计价 |
| `MTE3_AIC` | 仅 `eng` 输出，表示 AIC 侧 MTE3 搬运流水（如 L1 → GM），与 `FIXPIPE` 分开统计。`PipeUtilization.csv` 中的对应列为 `aic_mte3_time(us)` 和 `aic_mte3_ratio` |

THEO按`max(CUBE, MTE2, FIXPIPE)`估算AIC主体时延。AIV默认允许读写搬运重叠，主体时延取`max(VEC, MTE2_AIV, MTE3)`。读写搬运串行时，公式为`max(VEC, MTE2_AIV + MTE3)`。整算子的`kernel_body_latency`取AIC与AIV主体时延的较大值。与旧版相比，相同命令和输入的预测时延可能变化。THEO默认不计启动开销，此时`latency`等于`kernel_body_latency`。

#### 计算明细与张量

| `theoretical_analysis[]` 子字段 | 含义 |
|--------------------------------|------|
| `op_name` | DSL 中的 tileop 名称，例如 `gemm`、`mul`、`exp` |
| `op_type` | 当前 tileop 的核类型：`AIC` 或 `AIV`，与顶层整算子分类分开 |
| `core_num` | 当前条目使用的核数；AIV 条目为目标配置中的 AIV 核数，不是实测活跃核数 |
| `latency` | 当前 TileOp 的估时。AIV 向量计算已按 AIV 核数折算，与计入 `component_latency.VEC` 的该条耗时一致。GEMM 等 AIC 算子的子模型已考虑分核，时延可以包含模型内部的输入搬运 |
| `inputs`、`outputs` | 当前 tileop 的输入、输出张量列表 |
| `memory_access` | 与当前条目关联的搬运记录列表。若模型未单独记录搬运则可为空，例如向量操作复用已在 UB 的输入 |

以下字段用于顶层 `inputs[]`、`outputs[]` 和明细的 `inputs[]`、`outputs[]`；`memory_access[].tensor` 只包含 `name`、`shape`、`dtype`：

| 张量字段 | 含义 |
|----------|------|
| `name` | 顶层输入取自对齐公开 API 的 DSL 形参，单张量返回名为 `output`；明细使用实际 DSL 张量名，可以重复，不是唯一标识 |
| `shape` | JSON 维度数组，有关联的原生逻辑 shape 时优先展示，否则展示 DSL 建模 shape。不是内部分块大小；FA 的 `key` 仍是模型实际接收的转置布局 |
| `dtype` | 张量数据类型，如 `FP16`、`FP32` |
| `mem_loc` | 只在 `inputs[]`、`outputs[]` 中提供。向量计算在 `UB` 读写，GEMM 输入记录送入子模型的位置，输出为 `L0C`；访存的起止位置见 `memory_access` 的 `src_mem` / `dst_mem` |

顶层签名中每个张量单独占一行，明细中的 `shape` 数组也在一行内展示。

#### 访存明细

| `memory_access[]` 子字段 | 含义 |
|-------------------------|------|
| `src_mem` | 搬运起点，如 `GM`、`L2`、`UB` 或 `L0C` |
| `dst_mem` | 搬运终点，可能与下一条记录的起点相同。例如 `L0C → L2` 与 `L2 → UB` 是两段不同记录 |
| `bytes` | 该条记录的搬运字节数；对于 `tileop_costmodel`，是子模型对该路径的汇总量 |
| `time` | 这条记录单独估算出的耗时；未提供逐路径估时时为 `null`，不表示零耗时。模型内部可能已将该路径的代价计入流水 |
| `bandwidth` | 该条记录的有效聚合带宽，等于 `bytes / time`，带 `GB/s` 单位；`time` 为 `null` 时不输出。它是建模得到的多核合计有效带宽，不等于单核或配置中的峰值带宽 |
| `tensor` | 可选。指与该次显式读入或写出关联的张量，字段同上；`tileop_costmodel` 的路径汇总不附带单个张量 |

`GM` 为全局内存，`L2` 为二级缓存，`L1` 和 `L0A`/`L0B` 是 Cube 输入侧存储，`L0C` 是 Cube 结果缓冲，`UB` 是向量计算使用的统一缓冲区。搬运方向以 `src_mem` 和 `dst_mem` 为准，不能用有 `time` 的记录之和替代流水时延。

`theo` 不展示 GEMM 的 `GM → L2` 路径，但已配置的路径仍参与建模。GEMM 的 `L2 → L1` 明细展示该段的独立估时，不等同于汇总的 `component_latency.MTE2`。

### 6.3 eng 结果

`eng` 输出顶层时延、流水、利用率和访存汇总，不输出 `theoretical_analysis`。

`result.json` 不输出 `l2_hit_rate`，因为当前未统计 L2 缓存命中率。

**性能瓶颈快速判断：**

- `MTE2 > CUBE`：访存受限（带宽瓶颈），考虑提高 L2 命中率或减少搬运量
- `CUBE > MTE2`：计算受限（算力瓶颈），`cube_utilization_rate` 越高越好
- `cube_utilization_rate < 0.7`：tiling 参数可能不优。可在 `tuning_candidates` 中提供多个候选，模型会逐个仿真并选择主体时延最小者；候选数大于 2 时可查看 `tiling_info.tiling_search` 中各候选的预测时延。

---

## 7. 常见问题

**Q：如何一次预测多个算子？**

在输入 JSON 数组中添加多个对象即可，输出结果以 `<op_name>_<index>` 标识，例如 `Add_0`、`MatMul_0`，相同 `op_name` 的 `index` 依次递增。

也可以使用 profiler `op_summary` 或 `kernel_details` CSV 批量执行 `theo` 预测，并指定 `-s`。每条数据行保留自己的 `<op_name>_<index>` 结果键，即使该行不支持或失败，也不影响其他行继续处理。

## 8. PyTorch参考实现的生成与审核

- 从AscendC源码开始，使用[参考实现生成skill](skills/ascendc-to-pytorch-reference/SKILL.md)恢复算子契约，生成PyTorch实现与代表输入，并记录数值验证状态。
- 已有PyTorch参考实现时，使用[参考实现审核skill](skills/pytorch-reference-audit/SKILL.md)对照AscendC或Triton源码、导出图和THEO结果核对Cube、Vector和DMA。

两个skill随源码仓库提供。

## 9. A5 工程算子建模

根据 Ascend C 的 host tiling 和 kernel 建立或检查 Ascend 950 工程模型时，使用 [A5 算子工程性能建模技能](skills/ascend-c-a5-operator-modeling/SKILL.md)。其中的[可运行示例](skills/ascend-c-a5-operator-modeling/references/dsl_modeling_examples.md)演示如何核对尾块搬运、VF 指令和多读者共享缓冲的复用时机。

### 9.1 COPY 的视图与行距

- 普通 ND 搬运按 `valid_shape` 生效后的范围逐轴检查。显式切片限定可访问的元素，重复全切片仍可用完整的大源供给小目标。若要连续访问跨行的元素，可显式使用扁平切片，例如 `a[0:8]`。
- `gm_strides` 使用元组或列表，每个 GM 逻辑轴对应一个正整数，单位为元素。支持可在任务和循环内求值的整数表达式，例如 `T.copy(a[:2, 1:5], u, gm_strides=(P, 1))`。当 `P=9` 且元素为 uint8 时，读区间为 `[1, 5)` 和 `[10, 14)`。修改物理行距不会增加可访问的逻辑列数。
- 各轴均为整数下标时，操作数给出首地址。未指定行距的连续搬运可跨过相邻的完整行，但不能穿过父视图的空洞。声明行距时按有效形状和行距逐行访问。
- 显式 DMA（`data_copy`、`data_copy_pad`、`data_copy_ub2ub` 和 `multi_copy`）用末层下标确定起点，由描述符决定块长、间隔及补齐。每一段读写都必须落在分配和所有父视图内。嵌套切片按父步长换算起点，描述符步长仍使用指令本身的单位。空搬运不访问内存。非空请求的地址无法组合或越界时，在事件绑定阶段报错，与 L2 开关无关。
