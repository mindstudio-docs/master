# PyTorch 算子理论极限预测

`msopmodeling.pt_to_roofline` 根据 PyTorch 参考实现和一组样例输入，估算该算子在目标昇腾芯片上的理论极限时延。可以直接传入普通 Python 函数或 `torch.nn.Module` 实例，无需注册算子。预测可在 CPU 上运行。

## 运行一个矩阵乘法示例

使用 Python 3.10 或更高版本。从包含此接口的源码根目录安装 msOpModeling，并在同一环境中安装 PyTorch。如果已安装两者，可直接运行 Python 示例。

```shell
python -m pip install .
python -m pip install torch
```

下面的函数接收两个 64 × 64 的 FP16 张量，按位置传给 `matmul(a, b)`。省略硬件目标时使用内置的 910B1 配置。

```python
import torch
from msopmodeling import pt_to_roofline


def matmul(a, b):
    return a @ b


sample_inputs = [torch.ones((64, 64), dtype=torch.float16) for _ in range(2)]
result = pt_to_roofline(matmul, sample_inputs, op_name="matmul_fp16")

print(f"预测时延：{result.latency:.4f} μs")
print(f"Cube 浮点操作数：{result.cube_flops:.0f}")
assert result.cube_flops == 2 * 64**3
```

一次乘加计为两次浮点运算，因此这个矩阵乘法的 Cube 浮点操作数为 524288。时延取决于目标芯片和评估配置。

## 命令行加载 PyTorch 文件

在 `cases.json` 的对应记录中写入 `"op_name": "./my_add.py"`，然后执行 `msopmodeling theo -i cases.json -s 910B1`。相对路径以 JSON 所在目录为准，同一批中可混用内置算子名称和不同的 PyTorch 文件。完整输入及输出示例见[使用指南第 5.2 节](msopmodeling_user_guide.md#52-用同一组输入评估内置算子和自定义算子)。

请只使用可信的 JSON 和 Python 文件。工具加载文件时会执行模块顶层代码。文件可以定义顶层 `forward(x, y, ...)` 函数，也可以定义名为 `Model` 的 `torch.nn.Module` 子类并实现 `forward`。同时定义时优先使用 `Model`。

- 默认按 `input_shapes` 和 `input_precision` 的顺序创建只携带形状和类型的 PyTorch meta 张量，并按位置传入 `forward`。通过 `output_shapes` 和 `output_precision` 声明预期输出，工具按返回顺序核对张量，包括零维张量和重复引用。数字、字符串、`None` 等非张量元数据不计入输出张量列表。
- 自定义算子属性放在 JSON 的 `extra_param` 中。例如，`"extra_param": {"dim": 1}` 对应模块构造调用 `Model(dim=1)`，或顶层函数调用 `forward(x, dim=1)`。工具保留 `enable_fit`、`fit_param`、`allow_vf_fallback`、`fast_mode` 和 `tuning_candidates`，这些字段不会传给算子。仅当 `enable_fit` 为 `true` 时应用 `fit_param` 中的拟合系数。
- 如果长度、索引或张量值影响计算量，可在 JSON 的 `input_dict` 中提供生成样例所需的数据。此时文件需定义 `get_inputs(input_dict)`，用小写键读取输入字典，并按 `forward` 的位置参数顺序返回列表或元组，例如 `[x, indices]`。此模式可省略输出形状和精度。若填写，工具会按返回顺序逐个核对张量。

工具每次加载自定义文件时读取当前源码。对于只能近似建模的输入或输出类型（如 `torch.float64` 和复数），文件入口会返回 `InvalidPrecision`，避免将近似精度当作真实精度。若位置参数中包含嵌套列表、元组或字典，工具保留原结构传给 `forward`，并按 PyTorch 的遍历顺序在 `inputs` 中列出张量。THEO 的 `enable_fit` 只接受 JSON 布尔值，字符串 `"false"` 会返回 `InvalidConfig`。

当循环体或其直接调用的同模块函数、模型方法中有条件分支时，工具采用完整追踪，避免漏算仅在中间某几轮执行的操作。自动压缩循环时，工具会检查各次采样的返回张量数量、形状、精度和重复引用。若这些信息发生变化（例如每轮追加一个返回张量），则回退到完整追踪。压缩成功时，`result.json` 中的 `auto_loop.trip_count` 表示循环总次数，`auto_loop.theoretical_analysis_scope` 为 `first_iteration`，表示 `theoretical_analysis` 仅展示首轮样本。时延、总计算量和总访存量仍为整个算子的估计值。

## 调用参数

| 参数 | 说明 |
| --- | --- |
| `model_fn` | PyTorch 参考函数或 `torch.nn.Module` 实例。模块通过其 `forward` 方法参与追踪。 |
| `sample_inputs` | 按参考实现的位置参数顺序排列的样例输入列表。张量的形状、数据类型应与待评估的场景一致。 |
| `op_name` | 标记被评估算子的名称，默认 `"pt_golden"`。 |
| `target` | 用 `BuiltinHardwareTarget` 指定内建芯片，或用 `CustomHardwareTarget` 指定 YAML 文件。省略时使用 910B1。 |
| `eval_config` | 可选的 `EvalConfig`，理论预测需要开启 `aiv_mte23_parallel`。 |
| `layout_format` | 可选的张量布局。 |
| `costmodel_selection` | 可选的 `CostModelSelection`，用于选择成本模型。 |
| `effective_program_count` | 可选的 AIV 程序数上限，必须为正整数。仅用于 PyTorch 理论评估，按架构的 AIV 与 AIC 核数比向下取整到完整核组，不足一组时报错。 |
| `theo_frontend_config` | 可选的 `TheoFrontendConfig`，用于设置图追踪和算子映射方式。 |

参与评估的核数始终受 `target` 限制。例如，在 950PR_9579 上给定 2 个 AIC 和 4 个 AIV，传入 16 个程序仍只用 2 个 AIC 和 4 个 AIV，传入 3 个程序则用 1 个 AIC 和 2 个 AIV。两次评估都保留原始硬件配置。工程仿真由任务网格和映射决定并行度，不能传入 `effective_program_count`。

该接口按 AIV 的 MTE2 读入流水与 MTE3 写回流水可并行执行来估算时延。如果传入的后端配置要求两者串行，函数会在追踪算子前抛出 `ValueError`。

例如，沿用上面的函数和输入，在 950PR_9579 上预测，并要求使用 `torch.export` 追踪。关闭回退可直接查看导出失败的原因。

```python
from msopmodeling import ArchName, BuiltinHardwareTarget, TheoFrontendConfig

result = pt_to_roofline(
    matmul,
    sample_inputs,
    target=BuiltinHardwareTarget(ArchName.N950PR_9579),
    theo_frontend_config=TheoFrontendConfig(fallback_to_legacy_fx=False),
)
print(f"950PR_9579 预测时延：{result.latency:.4f} μs")
```

## 读取预测结果

函数返回 `OperatorResult` 对象，可直接读取数值进行比较。

| 属性 | 含义 |
| --- | --- |
| `latency` | 总预测时延，单位为微秒；理论建模不估算 kernel 启动开销，等于 `kernel_body_latency`。 |
| `kernel_body_latency` | 算子主体时延，单位为微秒；理论建模中等于 `latency`。 |
| `cube_flops` | Cube 语义运算量。浮点乘加和整数乘加均按每次 2 个操作计数，纯向量算子为 0。 |
| `data_transfer` | 各存储路径估算的搬运字节数，例如 `result.data_transfer.get("GM_2_L2", 0)`。 |
| `frontend_report` | 追踪诊断字典。`frontend` 给出所选的前端路径，发生回退时可查看 `fallback_reason`。 |

返回计算结果的部分切片时，模型按实际返回的范围估算 GM 写回。来自同一计算结果的切片按覆盖范围去重，直接返回输入视图不产生新写回。若变形使各切片无法按同一组坐标比较，则使用切片大小之和估算，最多计入一次完整结果。

默认先通过 `torch.export` 追踪。遇到可回退的导出错误时，会尝试 `legacy_fx`，这时可能使用真实样例执行参考函数或模块的 `forward`。如果实现会原地修改输入或更新模块状态，且调用后还要复用原对象，请用独立的样例张量和模块副本进行预测。

理论模型需要本次调用中各张量的具体形状。若索引或长度等输入值决定计算量，应提供代表该场景的实际数据。默认启用严格映射，遇到未支持的计算操作会报错。
