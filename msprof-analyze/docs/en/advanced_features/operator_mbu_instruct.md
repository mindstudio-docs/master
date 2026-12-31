# Operator MBU Analysis

This document describes the operator MBU analysis (`operator_mbu`) feature. It uses profile data to analyze the Model Bandwidth Utilization of key operators, outputs kernel-level memory access bytes and measured bandwidth details, and is intended for performance analysts who need to identify memory access efficiency bottlenecks.

## 1. Overview

The operator MBU analysis (`operator_mbu`) uses profile data to calculate Model Bandwidth Utilization (MBU) for key operators and helps identify how fully core operators use the chip theoretical HBM bandwidth.

The feature selects key operator types such as Matmul, FlashAttention, and GroupedMatmul from `COMPUTE_TASK_INFO` on the device side by opType. It then calculates access bytes from the kernel input/output shapes and data types, combines the result with the kernel duration and the chip theoretical peak HBM bandwidth, and outputs kernel-level MBU details. The results can be written to the `OperatorMBU` table in `cluster_analysis.db` or exported to `MBU.csv`.

Unlike MFU, MBU focuses on memory access efficiency. It replaces "FLOPs / peak compute capability" with "access bytes / peak HBM bandwidth". Access bytes are calculated directly from kernel shapes and dtypes during parsing and **do not depend on `with_flops` or msTX instrumentation on the collection side**. Only regular profile data with shape information is required.

`operator_mbu` is an independent analysis feature. It performs kernel-level analysis only and does not perform module-level aggregation.

## 2. Before You Start

**Environment Setup**

Install msprof-analyze. For details, see [msprof-analyze Installation Guide](../install_guide/msprof-analyze_install_guide.md).

**Data Preparation**

Collect profile data that contains kernel shape information. You do not need to enable `with_flops` or msTX. Key settings: `record_shapes=True` (retains input/output shapes and data types), `profiler_level` set to `Level1` or later, and `export_type` that includes `Db`.

The following example shows the configuration:

```python
experimental_config = torch_npu.profiler._ExperimentalConfig(
    profiler_level=torch_npu.profiler.ProfilerLevel.Level1,
    export_type=[
        torch_npu.profiler.ExportType.Db,
    ],
)

prof = torch_npu.profiler.profile(
    activities=[
        torch_npu.profiler.ProfilerActivity.CPU,
        torch_npu.profiler.ProfilerActivity.NPU,
    ],
    record_shapes=True,
    experimental_config=experimental_config,
    on_trace_ready=torch_npu.profiler.tensorboard_trace_handler("./result"),
)
```

> [!NOTE]
>
> * `record_shapes=True` retains kernel input/output shape and data type information. This information is required to calculate access bytes.
> * `export_type` must include `Db`. The parser must read the `COMPUTE_TASK_INFO` and `TASK` tables from the DB.
> * You are advised to set `profiler_level` to `Level1` or later so that the kernel information required for MBU calculation is collected.

## 3. Function Description

**Command Format**

```bash
msprof-analyze -m operator_mbu -d <profiling_path> [-o <output_path>] [--export_type <export_type>] [--chip_peak_bandwidth <GB/s>] [--step_id <step_id>]
```

**Option Description**

| Option | Required/Optional | Description |
| ---- | --------- | ---- |
| -m | Required | Set to `operator_mbu` to start operator MBU analysis. |
| -d | Required | Parent directory of the cluster profile data files. |
| -o | Optional | Analysis result output path. The default is the directory specified by `-d`. |
| --export_type | Optional | Analysis result export type. Valid values are `db` and `text`. The default is `db`. When set to `db`, results are written to `cluster_analysis.db`. When set to `text`, `MBU.csv` is generated. |
| --chip_peak_bandwidth | Optional | Theoretical peak HBM bandwidth of the chip, in GB/s. The value must be a finite positive number; invalid values cause an error. If this option is omitted, only access bytes and achieved bandwidth are output, and the MBU column is left empty. |
| --step_id | Optional | Analyze only kernels that start within the selected iteration time range. Both boundaries are included. If this option is omitted, all iterations are analyzed. |

For details about more options, see [Command-line Options and Parameters](./README.md#51-command-line-options-and-parameters) in msprof-analyze.

> [!NOTE]
> Current profile data (such as `device/info.json`) does not contain the chip model or peak HBM bandwidth. Therefore, you must pass the peak bandwidth for the target chip official specifications by using `--chip_peak_bandwidth`. If it is not passed, MBU cannot be calculated, but access bytes and achieved bandwidth are still output.

**Example**

```bash
msprof-analyze -m operator_mbu -d ./result --export_type text --chip_peak_bandwidth 1600
```

**Output Description**

msprof-analyze generates a `cluster_analysis_output` folder under the path specified by `-o` and generates the following results in that folder:

* When `--export_type` is set to `text`, the following file is generated:

    * `OperatorMbu/MBU.csv`: Kernel-level MBU details merged across all ranks. The file contains a `Rank ID` column to distinguish ranks.

* When `--export_type` is set to `db`, the `cluster_analysis.db` file is generated, and the following table is generated in the file:

    * `OperatorMBU`: Kernel-level MBU details merged across all ranks. The table contains a `rank_id` column to distinguish ranks.

For details about the output files, see [Output File Description](#4-output-file-description).

## 4. Output File Description

The following fields use `cluster_analysis.db` as an example. The content of `MBU.csv` is the same, except that column names use title-style headers with the first letter capitalized. For example, `achieved_bandwidth(GB/s)` corresponds to `Achieved Bandwidth(GB/s)`. Abbreviations remain uppercase. For example, `rank_id` corresponds to `Rank ID`, and `mbu` corresponds to `MBU`.

The main fields of `OperatorMBU` are as follows.

| Field Name | Description |
| -------- | ---- |
| rank_id | Rank ID. |
| kernel_name | Device-side kernel name. |
| op_type | Device-side operator type (for example, `MatMulV2`, `FlashAttentionScore`, and `GroupedMatmul`). |
| kernel_start(ns) | Kernel start time, in ns. |
| kernel_end(ns) | Kernel end time, in ns. |
| kernel_duration(ns) | Kernel execution duration, in ns. |
| access_bytes | Number of bytes accessed by the kernel, equal to the sum of input tensor bytes and output tensor bytes. |
| achieved_bandwidth(GB/s) | Actual memory access bandwidth calculated from the current kernel duration, in GB/s. |
| chip_peak_bandwidth(GB/s) | Theoretical peak HBM bandwidth passed by `--chip_peak_bandwidth`, in GB/s. Empty if not passed. |
| mbu | MBU ratio, not multiplied by 100%. Empty if peak bandwidth is not passed. |
| input_shapes | Kernel input shapes. |
| output_shapes | Kernel output shapes. |

## 5. Calculation Logic

### 5.1 Key Operator Selection

The parser reads the opType of each kernel from `COMPUTE_TASK_INFO` and selects key operators by operator type:

* Matmul: `MatMulV2`, `MatMulV3`
* FlashAttention: `FlashAttentionScore`
* GroupedMatmul: `GroupedMatmul`, `GroupedMatMul`

Operators of other types do not appear in `MBU.csv`. This method does not depend on `with_flops` or msTX Range on the collection side.

### 5.2 Access Byte Scope

`operator_mbu` estimates the memory access volume of a kernel as the sum of input and output tensor bytes:

```text
access_bytes = Σinput tensor bytes + Σoutput tensor bytes
```

The byte count of each tensor is calculated by multiplying the number of shape elements by the data type byte size, that is, `prod(shape) * dtype_size(dtype)`. `dtype_size` maps each data type to bytes per element (for example, `FLOAT`/`FLOAT32` uses 4 bytes, `FLOAT16`/`BF16` uses 2 bytes, `INT8`/`FP8`/`HIFLOAT8`/`FLOAT8_E4M3FN`/`FLOAT8_E5M2` uses 1 byte, and `INT64`/`DOUBLE` uses 8 bytes). `INT4`/`UINT4` uses 4 bits per element, with each tensor rounded up to a whole byte. The `DT_` prefix is supported. A missing or unknown dtype falls back to FP16 (2 bytes). Unknown types emit warnings and cache the query result to reduce repeated warnings; the fallback may overestimate or underestimate results.

**Shape limitations:** Tensors with dynamic or invalid dimensions (less than or equal to 0, such as -1), empty shapes, or parsing failures are skipped. The current input format cannot distinguish whether an empty shape is a scalar, missing information, or an empty separator, so empty shapes are not counted as a scalar with one element. Only parsable tensors in a kernel are accumulated. Skipping some tensors may underestimate access bytes and MBU; if all tensors are skipped, the kernel is not output. In these cases, add valid shapes and analyze the data again. Do not treat results based on partial tensors as complete memory traffic.

### 5.3 MBU

The MBU calculation formula is as follows:

```text
achieved_bandwidth = access_bytes / (kernel_duration(ns) * 1e-9)
mbu = achieved_bandwidth / chip_peak_bandwidth
```

`chipPeakBandwidth` comes from the `--chip_peak_bandwidth` option (GB/s, converted internally to Byte/s for calculation). The achieved bandwidth and chip peak bandwidth in the output are both in GB/s, and the MBU ratio is dimensionless. When the kernel duration or access bytes are invalid (less than or equal to 0), the kernel is not included in the results. The parser removes only completely duplicate query records and retains concurrent tasks with different `globalTaskId` values. If `--chip_peak_bandwidth` is not passed, the MBU and Chip Peak Bandwidth columns are left empty, and only access bytes and achieved bandwidth are output. Original precision is retained during calculation. At output, bandwidth is rounded to two decimal places and MBU to four decimal places.

## 6. Supported Operators

| Operator Family | Device-Side opType |
| ---- | ---- |
| Matmul | `MatMulV2`, `MatMulV3` |
| FlashAttention | `FlashAttentionScore` |
| GroupedMatmul | `GroupedMatmul`, `GroupedMatMul` |

> [!NOTE]
> Matmul and FlashAttention byte estimates use the sum of the input/output tensor bytes recorded for the kernel and do not represent measured hardware HBM traffic. For GroupedMatmul, the access byte scope depends on how the collection side records grouped shapes (concatenated tensors or per-group repetition). You are advised to validate the scope against real profile data that contains this operator before using it as the final definition.
