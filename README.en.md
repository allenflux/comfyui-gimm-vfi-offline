# GIMM-VFI

[简体中文](README.md) · English

## About

Interpolate adjacent frames with GIMM-VFI to increase playback smoothness or produce slow motion.

**Features**

- Set downsampling and interpolation factors independently
- Use a fixed seed across a frame sequence
- Return optical flow tensors alongside interpolated frames

<details>
<summary>Supported options for common parameters</summary>

- [(Down)Load GIMMVFI Model](#node-1) · `precision`  
  `fp32` · `bf16` · `fp16`

</details>

<a name="catalog"></a>

[Browse all 2 nodes and wiring diagrams](#ports)

## Examples

<details>
<summary>Interpolate between consecutive frames</summary>

Nodes · [(Down)Load GIMMVFI Model](#node-1) · [GIMM-VFI Interpolate](#node-2)

![Interpolate between consecutive frames (Chinese diagram)](docs-cn/art/workflow.svg)

![(Down)Load GIMMVFI Model wiring diagram](docs-cn/art/node-001.svg)

</details>

## ComfyUI workflow

Start with [(Down)Load GIMMVFI Model](#node-1).

1. Load the interpolation model.
2. Provide consecutive images.
3. Interpolate between adjacent frames.
4. Output the interpolated sequence.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-gimm-vfi-offline@1.0.5 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `GIMM-VFI Interpolate`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>(Down)Load GIMMVFI Model</summary>

Workflow ID `DownloadAndLoadGIMMVFIModel` · Menu `GIMM-VFI`

![(Down)Load GIMMVFI Model · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `COMBO` | Dropdown |
| Optional | `precision` | `COMBO` | `fp32` / `bf16` / `fp16` |
| Optional | `torch_compile` | `BOOLEAN` | Boolean |
| Output 1 | `gimmvfi_model` | `GIMMVIF_MODEL` | — |

</details>

<a name="node-2"></a>

<details>
<summary>GIMM-VFI Interpolate</summary>

Workflow ID `GIMMVFI_interpolate` · Menu `PyramidFlowWrapper`

![GIMM-VFI Interpolate · wiring diagram](docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `gimmvfi_model` | `GIMMVIF_MODEL` | — |
| Required | `images` | `IMAGE` | Image batch |
| Required | `ds_factor` | `FLOAT` | 0.01 to 1.0 |
| Required | `interpolation_factor` | `INT` | 1 to 100 |
| Required | `seed` | `INT` | Integer |
| Optional | `output_flows` | `BOOLEAN` | Boolean |
| Output 1 | `images` | `IMAGE` | Image batch |
| Output 2 | `flow_tensors` | `IMAGE` | Image batch |

</details>

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
