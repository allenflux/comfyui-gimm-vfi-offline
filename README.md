# GIMM-VFI

简体中文 · [English](README.en.md)

## 简介

使用 GIMM-VFI 估计相邻帧之间的运动并生成过渡帧。

**主要功能**

- 单独设置降采样与插帧倍数
- 支持固定种子处理连续帧
- 可在图像序列之外输出光流张量

<details>
<summary>常用参数的可选值</summary>

- [(Down)Load GIMMVFI Model](#node-1) · `precision`  
  `fp32` · `bf16` · `fp16`

</details>

<a name="catalog"></a>

[查看全部 2 个节点及接线图](#ports)

## 示例

<details>
<summary>在相邻画面之间生成过渡帧</summary>

相关节点　[(Down)Load GIMMVFI Model](#node-1) · [GIMM-VFI Interpolate](#node-2)

![在相邻画面之间生成过渡帧](docs-cn/art/workflow.svg)

![(Down)Load GIMMVFI Model 接线图](docs-cn/art/node-001.svg)

</details>

## ComfyUI 工作流

在画布上添加 [(Down)Load GIMMVFI Model](#node-1)。

载入插帧模型，将图像按时间顺序组成批次，生成相邻帧之间的过渡画面。检查快速移动物体的边缘，再按目标帧率导出视频。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-gimm-vfi-offline@1.0.5 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `GIMM-VFI Interpolate`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>(Down)Load GIMMVFI Model</summary>

工作流标识 `DownloadAndLoadGIMMVFIModel`　·　菜单 `GIMM-VFI`

![(Down)Load GIMMVFI Model · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `COMBO` | 下拉选项 |
| 可选 | `precision` | `COMBO` | `fp32` / `bf16` / `fp16` |
| 可选 | `torch_compile` | `BOOLEAN` | 布尔值 |
| 输出 1 | `gimmvfi_model` | `GIMMVIF_MODEL` | — |

</details>

<a name="node-2"></a>

<details>
<summary>GIMM-VFI Interpolate</summary>

工作流标识 `GIMMVFI_interpolate`　·　菜单 `PyramidFlowWrapper`

![GIMM-VFI Interpolate · 接线图](docs-cn/art/node-002.svg)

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

</details>

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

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
