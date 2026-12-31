# 算子性能建模工具开发指南

<br>

## 1. 预备知识

请参考 [《msOpModeling 开发指南》](../development_guide/develop_guide.md) 学习代码框架及核心流程介绍。

---

## 2. 开发环境准备

### 2.1 环境要求

- Python ≥ 3.10
- Git
- pip ≥ 23.0

### 2.2 克隆代码仓库

```shell
git clone https://gitcode.com/Ascend/msopmodeling.git
cd msopmodeling
```

### 2.3 创建并激活虚拟环境（可选）

**Linux / macOS：**

```shell
python3 -m venv .venv
source .venv/bin/activate
```

**Windows：**

```shell
python -m venv .venv
.venv\Scripts\activate
```

### 2.4 安装开发依赖

```shell
pip install -e ".[dev]" -i https://mirrors.aliyun.com/pypi/simple/
```

>[!NOTE] 说明
> `-e` 参数以可编辑模式安装，修改源码后无需重新安装即可生效。`.[dev]` 同时安装测试、构建等开发额外依赖。

---

## 3. 编译打包

```shell
python build.py
```

构建成功后，wheel 包生成至 `dist/` 目录：

```text
dist/
└── msopmodeling-x.x.x-py3-none-any.whl
```

其中 `x.x.x` 默认来自 `pyproject.toml` 的 `[project] version`。
`build.py` 默认读取 `pyproject.toml` 的 `[project] version`；显式传入 `--version` 时临时覆盖 wheel 版本，构建后自动恢复 `pyproject.toml`。

### 3.1 版本升级

默认版本维护在：

```toml
# pyproject.toml
[project]
version = "x.y.z"
```

`build.py` 自动读取此版本，无需另外修改脚本中的默认值。

升级步骤：

1. 修改 `pyproject.toml` 的 `[project] version`。
2. 执行 `python build.py`，或通过 `python build.py --version=x.y.z` 覆盖 wheel 版本。
3. 检查 `dist/` 下 wheel 文件名中的版本号。
4. 安装后执行 `msopmodeling -V`（或 `msopmodeling --version`），确认与 wheel 包名版本一致。

### 3.2 vfsimulator 随包安装

`build.py` 将 `third_party/wheels/vfsimulator-0.6.0.dev2-py3-none-any.whl` 展开到 `msopmodeling._internal._vendor.vfsimulator`，同时重写包内的绝对导入。原始 wheel 和环境中独立安装的 `vfsimulator` 不受影响。

从源码运行 VF 用例前，先执行 `pip install -e .`。可编辑安装将私有依赖写入当前环境的 `site-packages`；更新自带 wheel 后需重新执行安装命令。

---

## 4. 执行UT测试

```shell
python build.py test
```

输出类似如下，测试通过数与运行数相同即表示成功：

```text
============================== test session starts ==============================
...
========================= 42 passed in 3.21s =================================
```

如需单独执行某个测试文件：

```shell
python -m pytest tests/ut/cli/service/test_prediction_service.py -v
```

---

## 5. 项目结构说明

```text
msopmodeling/
├── src/
│   └── msopmodeling/                  # 唯一顶级包
│       ├── __init__.py                # 公开 API 重导出
│       ├── api.py                     # 对外 API 接口
│       ├── arch.py                    # 体系结构配置 API
│       ├── operator.py                # 算子建模 API
│       ├── tileop.py                  # TileOp 成本模型 API
│       ├── cli/                       # 命令行入口与应用层
│       │   ├── main.py                # CLI 入口
│       │   ├── argument_parser.py     # 参数解析
│       │   ├── config_loader.py       # 输入配置加载
│       │   ├── profiling_loader.py    # Profiler CSV 加载
│       │   ├── soc_catalog.py         # SoC 型号目录
│       │   ├── op_catalog.py          # 算子目录
│       │   ├── prediction_service.py  # 批量预测服务
│       │   └── result_writer.py       # 结果输出
│       └── _internal/                 # 私有引擎实现
│           ├── api/                   # 内部 API（operator_api/ 等）
│           ├── core/                  # 核心实现
│           │   ├── frontend/          # 前端：DSL 解析与 IR 构建
│           │   ├── backend/           # 后端：性能建模与评估
│           │   ├── pipeline/          # 流水线：端到端处理流程
│           │   ├── common/            # 公共定义（枚举、注册中心）
│           │   └── config/            # 芯片配置文件（arc_config/）
│           ├── ops/                   # 算子模型实现
│           │   ├── eng/               # 工程模式算子
│           │   └── theo/              # 理论模式算子
├── tests/                             # 宿主应用与集成测试
├── docs/                              # 用户文档
├── third_party/                       # 仓库自带的第三方预构建 wheel
├── build.py                           # 构建脚本
├── download_dependencies.py           # 依赖下载脚本
├── dependencies.json                  # 依赖声明
└── pyproject.toml                     # 项目配置
```

---

## 6. FAQ

### 6.1 执行测试时报 `ModuleNotFoundError: No module named 'core'`

**原因：** 仓库统一从 `src/` 导入命名空间包（如 `msopmodeling._internal.core`、`msopmodeling.cli`）。根目录 `pyproject.toml` 的 `[tool.pytest.ini_options]` 声明了 `pythonpath = ["src"]`，pytest 会自动完成注入。

**解决方案：** 确认从**项目根目录**运行 pytest，不要 `cd` 进子目录后运行，否则 pytest 不会读取根目录的配置：

```shell
# 正确：从项目根目录运行
python -m pytest tests/ut/ -v --tb=short
```

### 6.2 `python build.py` 提示 `hatch` 未安装

**解决方案：** 手动安装 hatch：

```shell
pip install hatch -i https://mirrors.aliyun.com/pypi/simple/
```

### 6.3 Windows 下激活虚拟环境失败

**解决方案：** 以管理员权限运行 PowerShell，先设置执行策略：

```shell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
.venv\Scripts\activate
```
