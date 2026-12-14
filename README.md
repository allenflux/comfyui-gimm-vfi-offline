# GIMM VFI

使用 GIMM-VFI 估计相邻帧之间的运动并生成过渡帧。先加载插帧模型，再接入按时间排列的图像批次，可用于提升视频流畅度或制作慢动作。

[节点索引](#catalog)　·　[打包说明](PACKAGING.md)　·　[许可协议](LICENSE)　·　[原版说明](#original)

## 使用示例

```mermaid
flowchart LR
    A["载入插帧模型"] --> B["输入连续图像"] --> C["计算帧间过渡"] --> D["输出插帧后的序列"]
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style C fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style D fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

## 安装与定位

接口参考版本 **1.0.5**　·　**2** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

在已配置对应 Registry 的 ComfyUI 环境中，使用以下命令安装指定版本。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-gimm-vfi-offline@1.0.5 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **(Down)Load GIMMVFI Model**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。蓝色表示必填项，橙色表示可选项，绿色表示输出。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [(Down)Load GIMMVFI Model](#node-1) | `DownloadAndLoadGIMMVFIModel` | 1 / 2 | `GIMMVIF_MODEL` |
| [GIMM-VFI Interpolate](#node-2) | `GIMMVFI_interpolate` | 5 / 1 | `IMAGE` |

<a name="node-1"></a>

### (Down)Load GIMMVFI Model

工作流标识 `DownloadAndLoadGIMMVFIModel`　·　菜单 `GIMM-VFI`

```mermaid
flowchart LR
    N["(Down)Load GIMMVFI Model"]
    A["model · COMBO"] -->|必填| N
    B["precision · COMBO<br/>torch_compile · BOOLEAN"] -->|可选| N
    N -->|输出| Z["gimmvfi_model · GIMMVIF_MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `COMBO` | 下拉选项 |
| 可选 | `precision` | `COMBO` | `fp32` / `bf16` / `fp16` |
| 可选 | `torch_compile` | `BOOLEAN` | 布尔值 |
| 输出 1 | `gimmvfi_model` | `GIMMVIF_MODEL` | — |

<a name="node-2"></a>

### GIMM-VFI Interpolate

工作流标识 `GIMMVFI_interpolate`　·　菜单 `PyramidFlowWrapper`

```mermaid
flowchart LR
    N["GIMM-VFI Interpolate"]
    A["gimmvfi_model · GIMMVIF_MODEL<br/>images · IMAGE<br/>ds_factor · FLOAT<br/>interpolation_factor · INT<br/>另有 1 项"] -->|必填| N
    B["output_flows · BOOLEAN"] -->|可选| N
    N -->|输出| Z["images · IMAGE<br/>flow_tensors · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `gimmvfi_model` | `GIMMVIF_MODEL` | — |
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `ds_factor` | `FLOAT` | 0.01 ～ 1.0 |
| 必填 | `interpolation_factor` | `INT` | 1 ～ 100 |
| 必填 | `seed` | `INT` | 整数 |
| 可选 | `output_flows` | `BOOLEAN` | 布尔值 |
| 输出 1 | `images` | `IMAGE` | 图像批次 |
| 输出 2 | `flow_tensors` | `IMAGE` | 图像批次 |

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-gimm-vfi-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-GIMM-VFI](https://github.com/kijai/ComfyUI-GIMM-VFI.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`5` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `2` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
