<div align="center">

# DeepSpeed Windows Wheels

**Готовые неофициальные `.whl`-сборки DeepSpeed для Windows — установка одной командой `pip`, без локальной компиляции CUDA.**

[![Releases](https://img.shields.io/github/v/release/daswer123/deepspeed-windows-wheels?include_prereleases&style=flat-square)](https://github.com/daswer123/deepspeed-windows-wheels/releases)
[![Python](https://img.shields.io/badge/Python-3.10%20%7C%203.11%20%7C%203.12-3776AB?style=flat-square&logo=python&logoColor=white)](#матрица-сборок)
[![CUDA](https://img.shields.io/badge/CUDA-11.8%20%7C%2012.1%20%7C%2012.8-76B900?style=flat-square&logo=nvidia&logoColor=white)](#матрица-сборок)
[![License](https://img.shields.io/github/license/daswer123/deepspeed-windows-wheels?style=flat-square)](LICENSE)

[English](README.md) | **Русский**

</div>

---

> [!TIP]
> **Новые сборки:** доступны свежие `.whl` **DeepSpeed `0.20.4`** для **Windows x64**, **Python 3.11 / 3.12** и **CUDA 12.8** (PyTorch `2.11+cu128`, 17 предсобранных C++/CUDA-операторов под `sm_75;80;86;89;90;120+PTX` — видеокарты RTX 20/30/40/50) в релизе [`0.20.4-cu128`](https://github.com/daswer123/deepspeed-windows-wheels/releases/tag/0.20.4-cu128).
> Предыдущие сборки (`0.11.2`, `0.12.6`, `0.13.1` под Python 3.10 / 3.11 и CUDA 11.8 / 12.1) остаются доступными ниже как есть.

---

## Зачем это нужно

У [Microsoft DeepSpeed](https://github.com/microsoft/DeepSpeed) официальная поддержка Windows ограничена, а локальная компиляция CUDA-операторов через MSVC + nvcc чаще падает, чем собирается. Здесь лежат уже собранные пакеты — просто выберите нужную связку **Python + CUDA** и поставьте через `pip`.

- **Рекомендация:** для современных окружений с PyTorch + CUDA 12.8 (Python 3.11 / 3.12) берите **`0.20.4` (`cu128`)**. Для старых сборок CUDA 11.8 / 12.1 наиболее полной остаётся `0.11.2`.
- **Пропустите `0.12.4-cpu`:** этот пре-релиз помечен как сломанный и не предназначен для использования.

---

## Матрица сборок

| DeepSpeed | Python | CUDA 11.8 | CUDA 12.1 | CUDA 12.8 |
| :--- | :---: | :--- | :--- | :--- |
| **0.20.4** *(новейшая)* | 3.11 | — | — | [`cp311 · cu128`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/0.20.4-cu128/deepspeed-0.20.4+cu128-cp311-cp311-win_amd64.whl) |
| **0.20.4** *(новейшая)* | 3.12 | — | — | [`cp312 · cu128`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/0.20.4-cu128/deepspeed-0.20.4+cu128-cp312-cp312-win_amd64.whl) |
| **0.13.1** | 3.10 | [`cp310 · cu118`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/13.1/deepspeed-0.13.1+cu118-cp310-cp310-win_amd64.whl) | [`cp310 · cu121`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/13.1/deepspeed-0.13.1+cu121-cp310-cp310-win_amd64.whl) | — |
| **0.13.1** | 3.11 | [`cp311 · cu118`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/13.1/deepspeed-0.13.1+cu118-cp311-cp311-win_amd64.whl) | [`cp311 · cu121`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/13.1/deepspeed-0.13.1+cu121-cp311-cp311-win_amd64.whl) | — |
| **0.12.6** | 3.10 | [`cp310 · cu118`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/12.6/deepspeed-0.12.6+cu118-cp310-cp310-win_amd64.whl) | [`cp310 · cu121`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/12.6/deepspeed-0.12.6+cu121-cp310-cp310-win_amd64.whl) | — |
| **0.12.6** | 3.11 | [`cp311 · cu118`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/12.6/deepspeed-0.12.6+.118-cp311-cp311-win_amd64.whl) | [`cp311 · cu121`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/12.6/deepspeed-0.12.6+cu121-cp311-cp311-win_amd64.whl) | — |
| **0.11.2** *(legacy)* | 3.10 | [`cp310 · cu118`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/11.2/deepspeed-0.11.2+cuda118-cp310-cp310-win_amd64.whl) | [`cp310 · cu121`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/11.2/deepspeed-0.11.2+cuda121-cp310-cp310-win_amd64.whl) | — |
| **0.11.2** *(legacy)* | 3.11 | [`cp311 · cu118`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/11.2/deepspeed-0.11.2+cuda118-cp311-cp311-win_amd64.whl) | [`cp311 · cu121`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/11.2/deepspeed-0.11.2+cuda121-cp311-cp311-win_amd64.whl) | — |

---

## Быстрая установка

Скачивать `.whl` вручную не нужно — передайте прямую ссылку в `pip install`. Убедитесь, что версия CUDA у вашего PyTorch совпадает с выбранным пакетом (`cu118`, `cu121` или `cu128`).

### DeepSpeed 0.20.4 *(новейшая, CUDA 12.8 / PyTorch `cu128`)*

```bash
# Python 3.11 + CUDA 12.8
pip install https://github.com/daswer123/deepspeed-windows-wheels/releases/download/0.20.4-cu128/deepspeed-0.20.4+cu128-cp311-cp311-win_amd64.whl

# Python 3.12 + CUDA 12.8
pip install https://github.com/daswer123/deepspeed-windows-wheels/releases/download/0.20.4-cu128/deepspeed-0.20.4+cu128-cp312-cp312-win_amd64.whl
```

> [!NOTE]
> Ставите через **`uv pip install`**? Поскольку DeepSpeed вшивает git-хэш в `METADATA` колеса, укажите `UV_SKIP_WHEEL_FILENAME_CHECK=1` (в PowerShell: `$env:UV_SKIP_WHEEL_FILENAME_CHECK=1; uv pip install <url>`). Обычный `pip install` работает без дополнительных флагов.

### DeepSpeed 0.11.2 *(legacy, рекомендуется для CUDA 11.8 / 12.1)*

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

## Частые вопросы

- **После установки `pip` показывает `0.20.4+9c9d227`, `0.11.2+unknown` или `0.13.1+fed2284`:** это косметика. DeepSpeed записывает в `METADATA` пакета суффикс сборки (`+unknown` или хэш коммита), а тег `+cu128`/`+cu121`/`+cuda118` есть только в имени файла. На работу не влияет.
- **Детали сборки `0.20.4+cu128`:** собрано с PyTorch `2.11.0+cu128` и CUDA Toolkit `12.8`, `TORCH_CUDA_ARCH_LIST="7.5;8.0;8.6;8.9;9.0;12.0+PTX"` (поддержка RTX 20/30/40/50) и 17 предсобранными Windows-совместимыми C++/CUDA-операторами (`fused_adam`, `cpu_adam`, `cpu_adagrad`, `cpu_lion`, `fused_lamb`, `fused_lion`, `fused_glu`, `transformer`, `transformer_inference`, `inference_core_ops`, `quantizer`, `spatial_inference`, `ragged_ops`, `random_ltd`, `stochastic_transformer`, `custom_collective`, `utils`).
- **Видеокарты AMD и ZLUDA:** не поддерживаются. DeepSpeed использует нативные CUDA-ядра NVIDIA, которые под эмуляцией ZLUDA падают с `CUDA error: operation not supported`.
- **Другие связки Python / CUDA:** если нужной комбинации нет в матрице, соберите wheel самостоятельно по инструкции [S95Sedan/Deepspeed-Windows](https://github.com/S95Sedan/Deepspeed-Windows).

---

## Благодарности и лицензия

Спасибо [S95Sedan](https://github.com/S95Sedan/Deepspeed-Windows) за патчи сборки под Windows и первые wheels для Python 3.11 + CUDA 12.1.

Лицензия — [MIT](LICENSE).
