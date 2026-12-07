# Background Remover

A lightweight, multilingual dark-mode desktop GUI for removing image backgrounds using [`rembg`](https://github.com/danielgatis/rembg), with on-demand model selection and confirmation prompts before downloading model weights.

## Features

- **Dark Mode Interface with Blue Accents:** Designed for low-glare desktop use, including dark-styled popups and title bar integration on Windows.
- **Multi-Language Support:** Automatically detects the system language on startup (falling back to **English** if undetectable or unsupported), with a dropdown selector for:
  - `Spanish`
  - `English`
  - `Italian`
  - `Portugues (Brasilian)`
  - `French`
- **Model Selection & Download Size Info:** Choose between two models directly in the UI, displaying approximate download sizes upfront and prompting for confirmation only when a model is not yet present locally:
  - **Normal (`u2net`):** Fast and balanced general cutout (~170 MB)
  - **Detailed finish (`bria-rmbg`):** Higher edge precision (~1.02 GB)
- **Optional Cutout Tweaks:** Toggle **Alpha Matting** and **Mask Post-Processing** (`post_process_mask`) before processing.
- **Fast Window Startup:** Heavy imaging and inference imports (`PIL` and `rembg`) are deferred until processing starts so the GUI window opens quickly.
- **Transparent PNG Output:** Saves results as `.png` with a localized suffix (`_transparent` / `_transparente` / `_trasparente`).

- <img width="607" height="445" alt="image" src="https://github.com/user-attachments/assets/99476ef9-8220-4586-b8d5-4421dc65d925" />


## Requirements

- Python 3.10+
- `Pillow`
- `rembg` (with its `onnxruntime` / `pymatting` dependencies)
- `PyInstaller` (only if building a standalone executable)

Install dependencies:

```bash
pip install pillow rembg
