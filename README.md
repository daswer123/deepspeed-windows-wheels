<div align="center">

# DeepSpeed Windows Wheels

**Pre-built unofficial DeepSpeed `.whl` packages for Windows — install in one `pip` command, no local CUDA compilation.**

[![Releases](https://img.shields.io/github/v/release/daswer123/deepspeed-windows-wheels?include_prereleases&style=flat-square)](https://github.com/daswer123/deepspeed-windows-wheels/releases)
[![Python](https://img.shields.io/badge/Python-3.10%20%7C%203.11%20%7C%203.12-3776AB?style=flat-square&logo=python&logoColor=white)](#wheel-matrix)
[![CUDA](https://img.shields.io/badge/CUDA-11.8%20%7C%2012.1%20%7C%2012.8-76B900?style=flat-square&logo=nvidia&logoColor=white)](#wheel-matrix)
[![License](https://img.shields.io/github/license/daswer123/deepspeed-windows-wheels?style=flat-square)](LICENSE)

**English** | [Русский](README.ru.md)

</div>

---

> [!TIP]
> **New builds:** Pre-built **DeepSpeed `0.20.4`** wheels for **Windows x64**, **Python 3.11 / 3.12**, and **CUDA 12.8** (PyTorch `2.11+cu128`, compiled with 17 native C++/CUDA ops for `sm_75;80;86;89;90;120+PTX` — RTX 20/30/40/50 series) are available under release [`0.20.4-cu128`](https://github.com/daswer123/deepspeed-windows-wheels/releases/tag/0.20.4-cu128).
> Legacy wheels (`0.11.2`, `0.12.6`, `0.13.1` for Python 3.10 / 3.11 and CUDA 11.8 / 12.1) remain available below as-is.

---

## Why This Exists

[Microsoft DeepSpeed](https://github.com/microsoft/DeepSpeed) has limited official Windows support, and compiling custom CUDA ops locally with MSVC + nvcc breaks more often than it works. Grab the wheel that matches your **Python** and **PyTorch CUDA** version and install directly via `pip`.

- **Recommendation:** Use **`0.20.4` (`cu128`)** for modern PyTorch + CUDA 12.8 setups (Python 3.11 / 3.12). For legacy CUDA 11.8 / 12.1 environments, `0.11.2` is the most feature-complete build.
- **Skip `0.12.4-cpu`:** That pre-release is marked broken and should not be used.

---

## Wheel Matrix

| DeepSpeed | Python | CUDA 11.8 | CUDA 12.1 | CUDA 12.8 |
| :--- | :---: | :--- | :--- | :--- |
| **0.20.4** *(latest)* | 3.11 | — | — | [`cp311 · cu128`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/0.20.4-cu128/deepspeed-0.20.4+cu128-cp311-cp311-win_amd64.whl) |
| **0.20.4** *(latest)* | 3.12 | — | — | [`cp312 · cu128`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/0.20.4-cu128/deepspeed-0.20.4+cu128-cp312-cp312-win_amd64.whl) |
| **0.13.1** | 3.10 | [`cp310 · cu118`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/13.1/deepspeed-0.13.1+cu118-cp310-cp310-win_amd64.whl) | [`cp310 · cu121`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/13.1/deepspeed-0.13.1+cu121-cp310-cp310-win_amd64.whl) | — |
| **0.13.1** | 3.11 | [`cp311 · cu118`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/13.1/deepspeed-0.13.1+cu118-cp311-cp311-win_amd64.whl) | [`cp311 · cu121`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/13.1/deepspeed-0.13.1+cu121-cp311-cp311-win_amd64.whl) | — |
| **0.12.6** | 3.10 | [`cp310 · cu118`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/12.6/deepspeed-0.12.6+cu118-cp310-cp310-win_amd64.whl) | [`cp310 · cu121`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/12.6/deepspeed-0.12.6+cu121-cp310-cp310-win_amd64.whl) | — |
| **0.12.6** | 3.11 | [`cp311 · cu118`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/12.6/deepspeed-0.12.6+.118-cp311-cp311-win_amd64.whl) | [`cp311 · cu121`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/12.6/deepspeed-0.12.6+cu121-cp311-cp311-win_amd64.whl) | — |
| **0.11.2** *(legacy)* | 3.10 | [`cp310 · cu118`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/11.2/deepspeed-0.11.2+cuda118-cp310-cp310-win_amd64.whl) | [`cp310 · cu121`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/11.2/deepspeed-0.11.2+cuda121-cp310-cp310-win_amd64.whl) | — |
| **0.11.2** *(legacy)* | 3.11 | [`cp311 · cu118`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/11.2/deepspeed-0.11.2+cuda118-cp311-cp311-win_amd64.whl) | [`cp311 · cu121`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/11.2/deepspeed-0.11.2+cuda121-cp311-cp311-win_amd64.whl) | — |

---

## Quick Install Commands

No manual download needed — pass the release URL straight to `pip install`. Make sure your installed PyTorch matches the CUDA version (`cu118`, `cu121`, or `cu128`).

### DeepSpeed 0.20.4 *(latest, CUDA 12.8 / PyTorch `cu128`)*

```bash
# Python 3.11 + CUDA 12.8
pip install https://github.com/daswer123/deepspeed-windows-wheels/releases/download/0.20.4-cu128/deepspeed-0.20.4+cu128-cp311-cp311-win_amd64.whl

# Python 3.12 + CUDA 12.8
pip install https://github.com/daswer123/deepspeed-windows-wheels/releases/download/0.20.4-cu128/deepspeed-0.20.4+cu128-cp312-cp312-win_amd64.whl
```

> [!NOTE]
> Installing with **`uv pip install`**? Because DeepSpeed embeds its git hash in wheel `METADATA`, pass `UV_SKIP_WHEEL_FILENAME_CHECK=1` (e.g. `$env:UV_SKIP_WHEEL_FILENAME_CHECK=1; uv pip install <url>` in PowerShell). Standard `pip install` works without extra flags.

### DeepSpeed 0.11.2 *(legacy recommended)*

```bash
# Python 3.10 + CUDA 11.8
pip install https://github.com/daswer123/deepspeed-windows-wheels/releases/download/11.2/deepspeed-0.11.2+cuda118-cp310-cp310-win_amd64.whl

# Python 3.10 + CUDA 12.1
pip install https://github.com/daswer123/deepspeed-windows-wheels/releases/download/11.2/deepspeed-0.11.2+cuda121-cp310-cp310-win_amd64.whl

# Python 3.11 + CUDA 11.8
pip install https://github.com/daswer123/deepspeed-windows-wheels/releases/download/11.2/deepspeed-0.11.2+cuda118-cp311-cp311-win_amd64.whl

# Python 3.11 + CUDA 12.1
pip install https://github.com/daswer123/deepspeed-windows-wheels/releases/download/11.2/deepspeed-0.11.2+cuda121-cp311-cp311-win_amd64.whl
```

### DeepSpeed 0.12.6

```bash
# Python 3.10 + CUDA 11.8
pip install https://github.com/daswer123/deepspeed-windows-wheels/releases/download/12.6/deepspeed-0.12.6+cu118-cp310-cp310-win_amd64.whl

# Python 3.10 + CUDA 12.1
pip install https://github.com/daswer123/deepspeed-windows-wheels/releases/download/12.6/deepspeed-0.12.6+cu121-cp310-cp310-win_amd64.whl

# Python 3.11 + CUDA 11.8
pip install https://github.com/daswer123/deepspeed-windows-wheels/releases/download/12.6/deepspeed-0.12.6+.118-cp311-cp311-win_amd64.whl

# Python 3.11 + CUDA 12.1
pip install https://github.com/daswer123/deepspeed-windows-wheels/releases/download/12.6/deepspeed-0.12.6+cu121-cp311-cp311-win_amd64.whl
```

### DeepSpeed 0.13.1

```bash
# Python 3.10 + CUDA 11.8
pip install https://github.com/daswer123/deepspeed-windows-wheels/releases/download/13.1/deepspeed-0.13.1+cu118-cp310-cp310-win_amd64.whl

# Python 3.10 + CUDA 12.1
pip install https://github.com/daswer123/deepspeed-windows-wheels/releases/download/13.1/deepspeed-0.13.1+cu121-cp310-cp310-win_amd64.whl

# Python 3.11 + CUDA 11.8
pip install https://github.com/daswer123/deepspeed-windows-wheels/releases/download/13.1/deepspeed-0.13.1+cu118-cp311-cp311-win_amd64.whl

# Python 3.11 + CUDA 12.1
pip install https://github.com/daswer123/deepspeed-windows-wheels/releases/download/13.1/deepspeed-0.13.1+cu121-cp311-cp311-win_amd64.whl
```

---

## Known Notes & FAQ

- **Installed version shows `0.20.4+9c9d227`, `0.11.2+unknown`, or `0.13.1+fed2284`:** Cosmetic only. DeepSpeed writes its internal build metadata (`+unknown` or git hash) into the wheel `METADATA`, while the `+cu128`/`+cu121`/`+cuda118` tag is part of the release filename. Functionality is unaffected.
- **0.20.4+cu128 build details:** Compiled against PyTorch `2.11.0+cu128` and CUDA Toolkit `12.8` with `TORCH_CUDA_ARCH_LIST="7.5;8.0;8.6;8.9;9.0;12.0+PTX"` (covering RTX 20/30/40/50 series) and 17 pre-compiled Windows-compatible C++/CUDA ops (`fused_adam`, `cpu_adam`, `cpu_adagrad`, `cpu_lion`, `fused_lamb`, `fused_lion`, `fused_glu`, `transformer`, `transformer_inference`, `inference_core_ops`, `quantizer`, `spatial_inference`, `ragged_ops`, `random_ltd`, `stochastic_transformer`, `custom_collective`, `utils`).
- **AMD GPUs / ZLUDA:** Not supported. DeepSpeed relies on native NVIDIA CUDA kernels that fail with `CUDA error: operation not supported` under ZLUDA emulation.
- **Other Python / CUDA combinations:** If you need a combination not listed in the matrix, compile from source following [S95Sedan/Deepspeed-Windows](https://github.com/S95Sedan/Deepspeed-Windows).

---

## Credits & License

Big thanks to [S95Sedan](https://github.com/S95Sedan/Deepspeed-Windows) for the Windows build patches and initial Python 3.11 + CUDA 12.1 wheels.

Licensed under the [MIT License](LICENSE).
