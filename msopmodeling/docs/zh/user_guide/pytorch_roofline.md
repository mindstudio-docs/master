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

## 调用参数

| 参数 | 说明 |
| --- | --- |
| `model_fn` | PyTorch 参考函数或 `torch.nn.Module` 实例。模块通过其 `forward` 方法参与追踪。 |
| `sample_inputs` | 按参考实现的位置参数顺序排列的样例输入列表。张量的形状、数据类型应与待评估的场景一致。 |
| `op_name` | 标记被评估算子的名称，默认 `"pt_golden"`。 |
| `backend_config` | 可选的 `BackendConfig`。传入时按该对象中的硬件目标和评估配置预测，优先于 `target`。 |
| `target` | 可选的 `BuiltinHardwareTarget` 或 `CustomHardwareTarget`。仅需切换芯片时传入此项即可。 |
| `theo_frontend_config` | 可选的 `TheoFrontendConfig`，用于设置图追踪和算子映射方式。 |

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
| `latency` | 总预测时延，单位为微秒，等于 `kernel_body_latency + kernel_launch_overhead`。 |
| `kernel_body_latency`、`kernel_launch_overhead` | 算子主体时延和启动开销，单位为微秒。默认配置下启动开销为 0。 |
| `cube_flops` | Cube 语义运算量。浮点乘加和整数乘加均按每次 2 个操作计数，纯向量算子为 0。 |
| `data_transfer` | 各存储路径估算的搬运字节数，例如 `result.data_transfer.get("GM_2_L2", 0)`。 |
| `frontend_report` | 追踪诊断字典。`frontend` 给出所选的前端路径，发生回退时可查看 `fallback_reason`。 |

默认先通过 `torch.export` 追踪。遇到可回退的导出错误时，会尝试 `legacy_fx`，这时可能使用真实样例执行参考函数或模块的 `forward`。如果实现会原地修改输入或更新模块状态，且调用后还要复用原对象，请用独立的样例张量和模块副本进行预测。

理论模型需要本次调用中各张量的具体形状。若索引或长度等输入值决定计算量，应提供代表该场景的实际数据。默认启用严格映射，遇到未支持的计算操作会报错。
