# computational_op_masking

This document describes the purpose and usage of cluster operator overlap linearity analysis. It measures, at step granularity, the duration and ratio of communication operators overlapped by compute operators, and compares metrics across ranks to locate performance bottlenecks. It is intended for users of `msprof-analyze` who analyze cluster profile data.

## 1. Overview

Large-scale cluster scenarios involve multiple compute nodes and massive amounts of data. Single-rank profile data statistics and analysis cannot evaluate the overlap degree of overall cluster operator execution.

The operator overlap linearity analysis feature (`computational_op_masking`) analyzes operator overlap durations across different parallelism scenarios during cluster training, covering both computation and communication components, to help users identify performance bottlenecks.

## 2. Preparations

**Environment Setup**

Install `msprof-analyze`. For details, see [msprof-analyze Installation Guide](../install_guide/msprof-analyze_install_guide.md).

**Data Preparation**

`msprof-analyze` requires an input directory containing the collected profile data. For instructions on how to collect such data, see [Preparations](./README.md#2-preparations).

## 3. Function

**Description**

Analyzes the collected cluster data by using the `computational_op_masking` feature of `msprof-analyze`.

**Syntax**

```bash
msprof-analyze -m computational_op_masking [--export_type <export_type>] [--step_id <step_id>] [--parallel_types <parallel_types>] -d <cluster_data> [-o <output_path>]
```

**Command-line Options**

| Option | Required/Optional | Description |
|--------|-------------------|-------------|
| -m | Required | Specifies the analysis feature. Set it to `computational_op_masking` to enable cluster operator overlap linearity analysis. |
| --export_type | Optional | Specifies the output file format. Currently, only the `db` format is supported. |
| --step_id | Optional | Specifies the step ID whose results are saved. If not configured, results for all steps are output by default. Example: `--step_id=1`. |
| --parallel_types | Optional | Defines the parallel relationship of communication operators on the timeline, which is used to calculate the communication overlap ratio.<br>Configuration format: separate multiple parallel stages with semicolons (`;`), and separate multiple parallel groups (hybrid parallelism) in each stage with commas (`,`). For example, `--parallel_types "tp,dp;dp"`.<br>You can obtain the value of this parameter from the `group_name` value of the `parallel_group_info` field in the `META_DATA` table in the collected profile data file `ascend_pytorch_profiler_{Rank_ID}.db`. |
| -d | Required | Specifies the parent directory of the cluster profile data files. |
| -o | Optional | Specifies the analysis result output directory. If not specified, results are saved to the directory specified by `-d`. |

For details about more options, see [Command-line Options and Parameters](./README.md#51-command-line-options-and-parameters) of `msprof-analyze`.

**Example**

Perform operator overlap linearity analysis of cluster profile data.

```bash
msprof-analyze -m computational_op_masking --export_type db --step_id 11 --parallel_types "tp,dp;dp" -d ./xxx/cluster_data -o ./xxx/output_path
```

**Output Description**

The `cluster_analysis_output/cluster_analysis.db` file is generated under the directory specified by `-o`, and the `ComputationalOperatorMaskingLinearity` table is generated in this file. For details about the output files, see [Output File Description](#4-output-file-description).

## 4. Output File Description

The following table describes fields in the `ComputationalOperatorMaskingLinearity` table.

| Field | Type | Description |
|-------|------|-------------|
| stepId | INTEGER | Iteration ID |
| parallelType | TEXT | Operator parallel mode |
| stepStartTime | INTEGER | Step start time |
| stepEndTime | INTEGER | Step end time |
| totalCommunicationOperatorTime | INTEGER | Total communication operator duration within a step |
| timeRatioOfStepCommunicationOperator | REAL | Ratio of total communication operator duration to total step duration |
| totalTimeWithoutCommunicationBlackout | INTEGER | Duration of communication operators not overlapped by compute operators within a step |
| ratioOfUnmaskedCommunication | REAL | Ratio of the duration of communication operators not overlapped by compute operators to the total step duration |

Time-related fields in the preceding table are in microseconds (μs).

**Output Analysis**

* Analyze computation and communication durations to identify performance bottlenecks.
* Compare duration metrics across ranks within the cluster to locate performance issues. For example, significant fluctuations in computation duration typically indicate inter-rank desynchronization or uneven compute rank performance. Excessive variance in communication duration suggests a need to prioritize troubleshooting for parameter plane network congestion or configuration anomalies.
