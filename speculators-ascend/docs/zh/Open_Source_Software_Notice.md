# Speculators-Ascend 开源软件声明（Open Source Software Notice）

本声明列出源码中有明确归属标注的第三方代码，以及项目配置声明的基础运行依赖和 Mooncake 可选依赖。项目源自 [vllm-project/speculators](https://github.com/vllm-project/speculators)，项目许可证见 [LICENSE](../../LICENSE)，子项目许可证见 [hs_connectors/LICENSE](../../hs_connectors/LICENSE)。

## 第三方代码及归属

| 来源 | 仓库中的用途 | 源文件标注的许可证及版权 |
| --- | --- | --- |
| [Z Lab DFlash](https://github.com/z-lab/dflash/blob/07ebd93db9f472af339b644bb70221ad8428328a/dflash/model.py) | [DFlash2 模型结构](../../src/speculators/models/dflash2/model_definitions.py) | MIT · Copyright (c) 2026 Z Lab |
| [Multipack Sampler](https://github.com/imoneoi/multipack_sampler) | [分布式批采样](../../src/speculators/train/distributed_batch_sampler.py) | MIT · Copyright (c) 2023 One |
| SpecForge 的 `specforge/core/loss.py` | [融合损失函数](../../src/speculators/losses/fused.py)，文件头另注明 Unsloth 和 Liger 的技术来源 | Apache-2.0 |
| [Hugging Face TRL](https://github.com/huggingface/trl/blob/3885117d6a1dd647d43befeddf0da482c505cb47/tests/test_kernels.py#L683) | [损失函数数值回归测试](../../tests/unit/models/test_loss_numerics.py) | Apache-2.0 · Copyright 2020-2026 The HuggingFace Team. All rights reserved. |

### MIT 许可文本

DFlash2 模型结构和分布式批采样代码的原始版权声明分别如下。两份源文件中的许可条款相同，在此合并展示。

```text
MIT License

Copyright (c) 2026 Z Lab
Copyright (c) 2023 One

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Python 运行依赖

下表依据 [pyproject.toml](../../pyproject.toml) 整理。链接指向各软件包的项目页，可按安装版本查阅其许可证和版权信息。表中的范围是安装约束，实际版本取决于安装环境。

| 软件包 | 版本约束 | 适用范围 |
| --- | --- | --- |
| [aiohttp](https://pypi.org/project/aiohttp/) | 未限定 | 基础依赖 |
| [click](https://pypi.org/project/click/) | 未限定 | 基础依赖 |
| [datasets](https://pypi.org/project/datasets/) | `>=4.0.0,<=5.1.0` | 基础依赖 |
| [httpx](https://pypi.org/project/httpx/) | 未限定 | 基础依赖 |
| [huggingface-hub](https://pypi.org/project/huggingface-hub/) | 未限定 | 基础依赖 |
| [loguru](https://pypi.org/project/loguru/) | `>=0.7.2,<=0.7.3` | 基础依赖 |
| [numpy](https://pypi.org/project/numpy/) | `>=2.0.0,<=2.5.4` | 基础依赖 |
| [openai](https://pypi.org/project/openai/) | `>=2.0.0` | 基础依赖 |
| [protobuf](https://pypi.org/project/protobuf/) | 未限定 | 基础依赖 |
| [psutil](https://pypi.org/project/psutil/) | 未限定 | 基础依赖 |
| [pydantic](https://pypi.org/project/pydantic/) | `>=2.0.0` | 基础依赖 |
| [pydantic-settings](https://pypi.org/project/pydantic-settings/) | `>=2.0.0` | 基础依赖 |
| [rich](https://pypi.org/project/rich/) | 未限定 | 基础依赖 |
| [safetensors](https://pypi.org/project/safetensors/) | 未限定 | 基础依赖 |
| [torch](https://pypi.org/project/torch/) | `>=2.9.0,<=2.14.1` | 基础依赖 |
| [torchaudio](https://pypi.org/project/torchaudio/) | 未限定 | 基础依赖 |
| [torchvision](https://pypi.org/project/torchvision/) | 未限定 | 基础依赖 |
| [tqdm](https://pypi.org/project/tqdm/) | `>=4.66.3,<=4.70.1` | 基础依赖 |
| [transformers](https://pypi.org/project/transformers/) | `>=5.0.0,<=5.19.0` | 基础依赖 |
| [typer](https://pypi.org/project/typer/) | `>=0.12.0` | 基础依赖 |
| [mooncake-transfer-engine](https://pypi.org/project/mooncake-transfer-engine/) | `>=0.3.12` | mooncake-cuda |
| [mooncake-transfer-engine-cuda13](https://pypi.org/project/mooncake-transfer-engine-cuda13/) | `>=0.3.13.post1` | mooncake-cuda13 |

仓库内的 [hs-connectors](../../hs_connectors/pyproject.toml) 也依赖 safetensors 和 torch，其中 torch 的版本约束为 `>=2.6`。主包的构建逻辑见 [setup.py](../../setup.py)。

## 适用范围

本声明面向源码使用者，不涵盖开发工具、传递依赖、运行镜像中的全部软件、模型权重或数据集。核对特定发行包或容器镜像时，请以该制品实际包含的组件、版本、版权声明和许可文本为准。
