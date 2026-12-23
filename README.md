# AWS SBG Study Jam — Setup Python

Install package Python untuk seminar dan praktikum lebih awal. Instalasi ini juga menyimpan package ke dalam **cache** lokal, jadi proses install saat seminar nanti jauh lebih cepat.

## Prasyarat

- **Python 3.13 atau lebih lama** (wajib untuk `.venv` bawaan Python; `uv` mengunduh Python 3.13 secara otomatis).
- Unduhan sekitar 100 MB dan ruang disk kosong sekitar 1 GB.
- Untuk Opsi 1, install [`uv`](https://docs.astral.sh/uv/getting-started/installation/).

## Cara Install

Jalankan salah satu opsi di bawah ini di dalam folder ini. Keduanya langsung memanggil Python dari `.venv`, jadi tidak perlu langkah `activate`.

### Opsi 1: Menggunakan `uv` (direkomendasikan)

**macOS / Linux (bash)**

```bash
uv venv --python 3.13 .venv
uv pip install --python .venv/bin/python -r requirements.txt
```

**Windows (cmd / PowerShell)**

```bat
uv venv --python 3.13 .venv
uv pip install --python .venv\Scripts\python.exe -r requirements.txt
```

### Opsi 2: Vanilla Python (`.venv`)

**macOS / Linux (bash)** — pakai `python3` jika versi default sudah 3.13 atau lebih lama:

```bash
python3.13 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
```

**Windows (cmd / PowerShell)** — jika tidak ada perintah `py`, pastikan `python --version` adalah 3.13 atau lebih lama lalu pakai `python`:

```bat
py -3.13 -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
```

## Verifikasi

Pastikan package utama bisa di-import secara offline (output: `OK`):

**macOS / Linux (bash)**

```bash
.venv/bin/python -c "import strands, litellm, pypdf; print('OK')"
```

**Windows (cmd / PowerShell)**

```bat
.venv\Scripts\python.exe -c "import strands, litellm, pypdf; print('OK')"
```

## Memakai Bersama Repo Seminar + Praktikum

Saat repo GitHub dibagikan nanti, langsung saja jalankan perintah `uv` atau `.venv` di dalam folder repo yang baru. Instalasi akan lebih cepat karena package sudah tersimpan di cache lokal `uv` / `pip`.

## Smart App Control & Python 3.13

`requirements.txt` mengunci versi `litellm==1.91.5` (rilis terakhir yang murni Python) agar Windows 11 Smart App Control tidak memblokir file `_rust` (`DLL load failed while importing _rust`). Versi ini membutuhkan **Python 3.13 atau lebih lama** — jangan upgrade `litellm` atau membuat `.venv` dengan Python 3.14. Smart App Control tidak perlu dimatikan.
