<div align="center">

# DeepSpeed Windows Wheels

**Готовые неофициальные `.whl`-сборки DeepSpeed для Windows — установка одной командой `pip`, без локальной компиляции CUDA.**

[![Releases](https://img.shields.io/github/v/release/daswer123/deepspeed-windows-wheels?include_prereleases&style=flat-square)](https://github.com/daswer123/deepspeed-windows-wheels/releases)
[![Python](https://img.shields.io/badge/Python-3.10%20%7C%203.11-3776AB?style=flat-square&logo=python&logoColor=white)](#матрица-сборок)
[![CUDA](https://img.shields.io/badge/CUDA-11.8%20%7C%2012.1-76B900?style=flat-square&logo=nvidia&logoColor=white)](#матрица-сборок)
[![License](https://img.shields.io/github/license/daswer123/deepspeed-windows-wheels?style=flat-square)](LICENSE)

[English](README.md) | **Русский**

</div>

---

> [!IMPORTANT]
> **Архивный статус:** репозиторий хранит готовые сборки **как есть** для **Windows x64**, **Python 3.10 / 3.11** и **CUDA 11.8 / 12.1** (DeepSpeed `0.11.2`, `0.12.6`, `0.13.1`).
> Новые сборки под Python 3.12+ или CUDA 12.4 / 12.8+ здесь не собираются. Если нужна более свежая связка — соберите wheel самостоятельно по гайду [S95Sedan/Deepspeed-Windows](https://github.com/S95Sedan/Deepspeed-Windows) или поищите сборки сообщества.

---

## Зачем это нужно

У [Microsoft DeepSpeed](https://github.com/microsoft/DeepSpeed) официальная поддержка Windows ограничена, а локальная компиляция CUDA-операторов через MSVC + nvcc чаще падает, чем собирается. Здесь лежат уже собранные пакеты — просто выберите нужную связку **Python + CUDA** и поставьте через `pip`.

- **Рекомендация:** версия `0.11.2` — самая полная по возможностям в этой подборке.
- **Пропустите `0.12.4-cpu`:** этот пре-релиз помечен как сломанный и не предназначен для использования.

---

## Матрица сборок

| DeepSpeed | Python | CUDA 11.8 | CUDA 12.1 |
| :--- | :---: | :--- | :--- |
| **0.11.2** *(рекомендуется)* | 3.10 | [`cp310 · cu118`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/11.2/deepspeed-0.11.2+cuda118-cp310-cp310-win_amd64.whl) | [`cp310 · cu121`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/11.2/deepspeed-0.11.2+cuda121-cp310-cp310-win_amd64.whl) |
| **0.11.2** *(рекомендуется)* | 3.11 | [`cp311 · cu118`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/11.2/deepspeed-0.11.2+cuda118-cp311-cp311-win_amd64.whl) | [`cp311 · cu121`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/11.2/deepspeed-0.11.2+cuda121-cp311-cp311-win_amd64.whl) |
| **0.12.6** | 3.10 | [`cp310 · cu118`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/12.6/deepspeed-0.12.6+cu118-cp310-cp310-win_amd64.whl) | [`cp310 · cu121`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/12.6/deepspeed-0.12.6+cu121-cp310-cp310-win_amd64.whl) |
| **0.12.6** | 3.11 | [`cp311 · cu118`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/12.6/deepspeed-0.12.6+.118-cp311-cp311-win_amd64.whl) | [`cp311 · cu121`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/12.6/deepspeed-0.12.6+cu121-cp311-cp311-win_amd64.whl) |
| **0.13.1** | 3.10 | [`cp310 · cu118`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/13.1/deepspeed-0.13.1+cu118-cp310-cp310-win_amd64.whl) | [`cp310 · cu121`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/13.1/deepspeed-0.13.1+cu121-cp310-cp310-win_amd64.whl) |
| **0.13.1** | 3.11 | [`cp311 · cu118`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/13.1/deepspeed-0.13.1+cu118-cp311-cp311-win_amd64.whl) | [`cp311 · cu121`](https://github.com/daswer123/deepspeed-windows-wheels/releases/download/13.1/deepspeed-0.13.1+cu121-cp311-cp311-win_amd64.whl) |

---

## Быстрая установка

Скачивать `.whl` вручную не нужно — передайте прямую ссылку в `pip install`. Убедитесь, что версия CUDA у вашего PyTorch совпадает с выбранным пакетом (`cu118` или `cu121`).

### DeepSpeed 0.11.2 *(рекомендуется)*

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

- **После установки `pip` показывает `0.11.2+unknown` или `0.13.1+fed2284`:** это косметика. DeepSpeed записывает в `METADATA` пакета суффикс сборки (`+unknown` или хэш коммита), а тег `+cuda118`/`+cu121` есть только в имени файла. На работу не влияет.
- **Видеокарты AMD и ZLUDA:** не поддерживаются. DeepSpeed использует нативные CUDA-ядра NVIDIA, которые под эмуляцией ZLUDA падают с `CUDA error: operation not supported`.
- **Python 3.12+ или CUDA 12.4 / 12.8+:** готовых сборок в этом репозитории нет — соберите wheel самостоятельно по инструкции [S95Sedan/Deepspeed-Windows](https://github.com/S95Sedan/Deepspeed-Windows).

---

## Благодарности и лицензия

Спасибо [S95Sedan](https://github.com/S95Sedan/Deepspeed-Windows) за патчи сборки под Windows и первые wheels для Python 3.11 + CUDA 12.1.

Лицензия — [MIT](LICENSE).
