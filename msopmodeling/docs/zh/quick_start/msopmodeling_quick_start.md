# 算子性能建模工具快速入门

<br>

## 1. 简介

**msOpModeling** 是昇腾 NPU 算子性能建模工具，无需真实硬件即可预测算子时延。支持理论极限（`theo`）和工程可达（`eng`）两种建模模式。

---

## 2. 环境要求

- Python ≥ 3.10

---

## 3. 安装

当前最新版本为预发布版本（如 `26.3.0b1`），请使用 `--pre` 安装最新预发布版本；不使用 `--pre` 时 pip 会跳过预发布版本并安装旧版。详情参见 [《msOpModeling 安装指南》](../install_guide/msopmodeling_install_guide.md)。

```shell
pip install --pre msopmodeling
```

> 如果下载速度慢，请按 Ctrl + C 中止，在命令后追加 `-i https://mirrors.aliyun.com/pypi/simple/` 再次执行。

安装后验证：

```shell
msopmodeling -h
msopmodeling --version
msopmodeling -V
```

---

## 4. 准备输入文件

`-i` 根据文件内容自动识别 JSON 数组、profiler `op_summary` CSV（包含 `Op Name`、`OP Type` 列）或 `kernel_details` CSV（包含 `Name`、`Type`、`Accelerator Core` 列），不依赖文件名或扩展名。JSON 继续支持 `theo` 和 `eng`；CSV 仅支持 `theo`，且必须指定 `-s`。

以理论极限模式的ADD算子为例，将如下内容保存为 `input.json`：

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
字段说明

| 字段 | 类型 | 必填 | 说明 |
|------|------|----|------|
| `op_name` | string | 是 | 算子名称，如 `"MatMul"`、`"Add"` |
| `input_shapes` | list[list[int]] | 是 | 各输入 Tensor 的形状，如 `[[2048, 512], [512, 1024]]` |
| `output_shapes` | list[list[int]] | 是 | 各输出 Tensor 的形状 |
| `input_precision` | list[string] | 是 | 各输入 Tensor 的数据类型，如 `["FLOAT16", "FLOAT16"]` |
| `output_precision` | list[string] | 是 | 各输出 Tensor 的数据类型 |
| `target` | object | 未指定 `-s` 时必填 | 硬件目标，可在其中指定 `aic_core_num` 和 `aiv_core_num`，默认使用芯片最大核数 |

也可以直接使用上述两种 profiler CSV。CSV 形状单元格以分号 `;` 分隔 Tensor，以逗号 `,` 分隔维度；空的 Tensor 片段表示标量 `[]`，不能删除。例如 `;2048,512;` 表示 `[[], [2048, 512], []]`；`N/A` 是无效值，不表示标量。

CSV 使用所选 SoC 的最大核数和模型默认属性，不从 `Block Num` 推断物理核数，不从 `ND` 推断 attention 的语义布局，也不推断其他算子属性。缺少必需属性会导致该行失败；即使模型有默认值，也不保证还原真实语义，例如 ReduceSum 默认归约最后一轴。


---

## 5. 运行

以下示例中的 `<soc-type>` 请替换为实际支持的 SoC 型号，可用值可通过 `msopmodeling -h` 查看。

```shell
# 理论极限模式，结果写入默认目录 msopmodeling_output_{time}/
msopmodeling theo -i input.json -s <soc-type>

# 工程可达模式，结果写入 result_dir/
msopmodeling eng -i input.json -s <soc-type> -o result_dir

# profiler op_summary CSV，仅支持理论极限模式，必须指定芯片
msopmodeling theo -i op_summary.csv -s <soc-type> -o result_op_summary

# profiler kernel_details CSV，同样使用理论极限模式
msopmodeling theo -i kernel_details.csv -s <soc-type> -o result_kernel_details
```

**参数说明：**

| 参数 | 必填 | 说明 |
|------|----|------|
| `theo` / `eng` | 是  | 指定整个批次的建模模式 |
| `list` | 否  | 指定时查询算子清单；省略时执行性能预测 |
| `-i / --input` | 预测时必填 | 输入文件路径，按内容识别 JSON 数组或上述两种 CSV；CSV 仅支持 `theo`；`list` 不接受此参数 |
| `-o / --output` | 否  | 输出目录；`theo` 只写入 `result.json`，`eng` 还会写入与结果键同名的交付件目录；默认在当前工作目录下使用 `msopmodeling_output_{time}`，`time` 为本地时间 `YYYYMMDDHHMMSS`；不存在时自动创建，已存在时直接复用；`list` 不接受此参数 |
| `-s / --soc-type` | 清单查询、CSV 预测时必填 | 可选值可通过 `msopmodeling -h` 查看；JSON 预测可改由每个算子提供结构化 `target`，两种方式不能同时使用 |
| `-v / --verbose` | 否  | 输出 DEBUG 级别详细日志 |
| `-h / --help` | 否  | 显示帮助信息并退出 |
| `-V / --version` | 否  | 显示版本和构建信息并退出（全局命令可用） |

### 5.1 查看指定模式下的算子清单

```shell
msopmodeling theo list -s <soc-type>
msopmodeling eng  list -s <soc-type>
```

`list` 按算子注册的架构支持范围查询清单，不接受 `-i`、`-o`，也不会产生输出文件；`-s` 必填。输出顺序固定为 `Backend`、`SoC`、`Arch family` 和 `Operators`，算子别名跟在主名称后方的圆括号中。省略 `list` 时执行性能预测。

---

## 6. 查看输出结果

`theo` 理论建模只输出 `result.json`，不生成其他交付件：

```text
result_dir/
└── result.json          # 所有算子的预测结果
```

使用 `-o` 指定结果目录。执行 `theo` 命令时，若某条请求在 `output_options` 中开启导出或指定非 `null` 的 `output_dir`，该条请求会返回 `InvalidConfig`。

`eng` 工程建模默认在 `result.json` 之外为每个算子生成 `trace.json` 和性能 CSV，放在与结果键同名的目录中（例如 `Add_0/`）。显式提供输出策略时，只导出策略中启用的文件。导出开关须用 JSON 布尔值 `true` 或 `false`。

> 输出目录不存在时会自动创建；已存在时直接复用，仅覆盖本次生成的同名文件，不清理旧交付件。

输出结果的键为 `<op_name>_<index>`，`index` 针对相同 `op_name` 独立从 0 开始递增。成功结果的顶层 `op_name` 与结果键中的名称一致，保留输入名称的拼写和别名，例如 `MatMulV3` 对应 `MatMulV3_0`。CSV 每条数据行按输入顺序参与对应 `op_name` 的编号（不含表头），不支持或无效的行也占用编号，不会跳过后重新编号。成功行保留正常的 `latency` 等预测字段，并附带 CSV 来源信息；不支持、无效或预测失败的行保留来源信息，并记录 `error` 和 `error_kind`，不能当作有效时延结果。

CSV 的单行错误不会中断后续行处理。处理结束后，终端按错误类别分组汇总，只要有失败或不支持的行，工具会先保存结果，再以退出码 `1` 结束。文件无法读取、格式无法识别或 `-s` 指定的型号缺少 `theo` 配置时，工具直接终止，不进入逐行容错流程。

以下示例来自第 4 节输入（Add 2048×2048、FLOAT16）在 A2 上的实际运行结果：

```json
{
  "Add_0": {
    "op_name": "Add",
    "latency": "10.944041748206132μs",
    "kernel_body_latency": "10.944041748206132μs",
    "component_latency": {
      "CUBE": "0.0μs",
      "MTE1": "0.0μs",
      "MTE2": "0.0μs",
      "FIXPIPE": "0.0μs",
      "VEC": "0.7622943827027027μs",
      "MTE2_AIV": "10.944041748206132μs",
      "MTE3": "5.5370349834983505μs"
    },
    "cube_utilization_rate": 0.0,
    "vec_utilization_rate": 0.06965382627744932,
    "memory_traffic": {
      "GM_2_UB": "16777216.0B",
      "UB_2_GM": "8388608.0B"
    },
    "op_type": "AIV",
    "inputs": [
      {"name": "input", "shape": [2048, 2048], "dtype": "FP16"},
      {"name": "other", "shape": [2048, 2048], "dtype": "FP16"}
    ],
    "outputs": [
      {"name": "output", "shape": [2048, 2048], "dtype": "FP16"}
    ],
    "optimization_hints": [
      {"算子性能影响表征": "访存", "根因": "访存流水主导", "瓶颈定位结果": "计算占比 6.97%，访存占比 100.00%"}
    ]
  }
}
```

顶层 `op_type` 描述整个算子的核类型，值为 `AIC`、`AIV` 或 `MIX`。`theoretical_analysis` 按 tileop 记录理论明细，其中每条记录的 `op_type` 和 `core_num` 分别表示该 tileop 使用的核类型和核数；AIV 条目的 `core_num` 使用目标配置中的 AIV 核数。顶层 `latency` 是汇总后的算子时延。以下为其中一条记录的节选：

```json
{
  "op_name": "add",
  "op_type": "AIV",
  "core_num": 48,
  "latency": "0.7622943827027027μs",
  "inputs": [
    {
      "name": "input",
      "shape": [2048, 2048]
    },
    {
      "name": "other",
      "shape": [2048, 2048]
    }
  ],
  "outputs": [
    {
      "name": "output",
      "shape": [2048, 2048]
    }
  ],
  "memory_access": [
    {"src_mem": "GM", "dst_mem": "UB", "bytes": 8388608, "time": "5.472020874103066μs", "bandwidth": "1533GB/s"},
    {"src_mem": "GM", "dst_mem": "UB", "bytes": 8388608, "time": "5.472020874103066μs", "bandwidth": "1533GB/s"},
    {"src_mem": "UB", "dst_mem": "GM", "bytes": 8388608, "time": "5.5370349834983505μs", "bandwidth": "1515GB/s"}
  ]
}
```

**关键字段解读：**

微秒字段在 `result.json` 中以字符串形式输出，值尾部附加 `μs`，例如 `"10.94μs"`；下表中的 μs 表示其单位。

| 字段 | 单位    | 含义                             |
|------|-------|--------------------------------|
| `op_name` | -     | 本次预测的算子名称                      |
| `latency` | μs    | **算子总时延**（核心指标），流水仿真给出的端到端时延   |
| `kernel_body_latency` | μs    | kernel 主体耗时，理论建模中等于 `latency`             |
| `cube_flops` | -     | Cube 语义运算量；AIC / MIX 算子输出，纯向量（AIV）算子不输出该字段 |
| `component_latency.CUBE` | μs    | Cube 矩阵运算单元耗时（向量算子为 0）          |
| `component_latency.MTE1` | μs    | Cube 核 L1→L0 数据搬运耗时             |
| `component_latency.MTE2` | μs    | Cube 侧输入搬运流水估时             |
| `component_latency.MTE2_AIV` | μs    | 向量侧输入搬运流水估时，如 GM→UB 或 L2→UB   |
| `component_latency.MTE3` | μs    | 向量侧写回流水估时；最终输出写回 GM 时为 UB→GM，中间结果落 L2 时为 UB→L2 |
| `component_latency.MTE3_AIC` | μs | 仅 `eng` 输出，AIC 侧 MTE3 搬运流水估时 |
| `component_latency.FIXPIPE` | μs    | Cube 后处理流水段耗时（执行 bias 加、量化、格式转换等后处理） |
| `component_latency.VEC` | μs    | 向量运算耗时（向量算子为主要耗时段）             |
| `cube_utilization_rate` | -     | Cube 单元利用率，越接近 `1.0` 说明计算效率越高  |
| `vec_utilization_rate` | -     | 向量单元利用率                        |
| `active_core_num.*` | - | 仅 `eng`：每个流水实际使用的 AIC 核数或 AIV lane 数，例如 `"VEC": 48`；`eng` 的 `component_latency` 已按该核数折算为每核平均值，`theo` 不输出该字段 |
| `memory_traffic` | B | 各存储层间的数据搬运量，字段名反映具体搬运路径（如 `GM_2_UB`、`UB_2_GM`）。字节数以字符串输出并在尾部追加 `B`，例如 `"16777216.0B"`。`theo` 将中间结果的 L2 写回记为 `*_2_L2`，最终输出写回记为 `*_2_GM`。最终输出在同一计算图中仍可命中 L2，无需另计一次 L2 写回 |
| `optimization_hints` | - | 性能优化提示列表，每项包含算子性能影响表征、根因和瓶颈定位结果；theo 与 eng 都会输出，theo 至少给出计算/访存占比的瓶颈提示 |
| `theoretical_analysis[].op_name` | -     | 理论分析条目对应的 tileop 名称             |
| `op_type` | - | 整个算子的核类型：`AIC`、`AIV` 或 `MIX` |
| `theoretical_analysis[].op_type` | - | 该 tileop 的核类型：`AIC` 或 `AIV` |
| `theoretical_analysis[].core_num` | -     | 该条记录使用的核数；AIV 条目为目标配置中的 AIV 核数 |
| `theoretical_analysis[].inputs[].name` | - | 实际引用的 DSL 张量名，可以重复 |
| `theoretical_analysis[].inputs[].shape` | -     | 输入 tensor 的逻辑 shape，按原生多维形状展示 |
| `theoretical_analysis[].outputs[].shape` | -     | 输出 tensor 的逻辑 shape，按原生多维形状展示 |
| `theoretical_analysis[].latency` | μs    | TileOp 模型估时；AIV 向量计算已按核数折算，与计入 VEC 流水的该条耗时一致 |
| `theoretical_analysis[].memory_access[].time` | μs    | 单独估算的搬运耗时；`null` 表示未提供逐路径耗时，不等于零 |
| `theoretical_analysis[].memory_access[].src_mem` / `dst_mem` | - | 搬运的起点和终点 |
| `theoretical_analysis[].memory_access[].bytes` | Bytes | 单次数据搬运量                        |
| `theoretical_analysis[].memory_access[].bandwidth` | GB/s | `bytes / time` 得到的有效聚合带宽；`time` 为 `null` 时不输出 |

完整的顶层、张量、访存明细和 CSV 失败字段见[用户指南：theo 结果字段](../user_guide/msopmodeling_user_guide.md#62-theo-结果字段)。

**性能瓶颈快速判断（向量算子）：**

- `MTE2_AIV > VEC`：访存受限（带宽瓶颈），数据搬运耗时主导，可考虑提高 L2 命中率或减少搬运量
- `VEC > MTE2_AIV`：计算受限（算力瓶颈），`vec_utilization_rate` 越高越好
