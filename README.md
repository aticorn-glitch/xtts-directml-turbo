# XTTS DirectML Turbo

Run XTTS v2 on AMD GPUs (DirectML) 3x faster than CPU

## Why?
XTTS does not support AMD GPUs on Windows.

This project fixes that.


# XTTS DirectML Turbo

This project provides a **"Plug & Play"** script that accelerates the XTTS v2 model using **AMD GPUs (DirectML)**, making it ~3x faster than running on CPU.

If you have an AMD graphics card (or any DirectML-compatible hardware) and are tired of slow CPU inference times during voice cloning with XTTS, this is exactly what you need.

## Features
- **True Plug & Play**: Install and run!
- **Auto-Fallback System**: If a compatible GPU or `torch-directml` is not found, the script won't crash silently. It notifies you and gracefully **falls back to CPU mode**.
- **Smart Environment Checks**: Clear, human-readable error warnings for missing dependencies or files.
- **Easy API Wrapper**: A simple `synthesize()` function you can integrate into your apps with just one line of code.
- **Gradio GUI & HF Spaces**: A beautiful web interface out-of-the-box, ready to be hosted on HuggingFace Spaces.

## Installation

Option 1: **Quick Install via Pip (CLI usage)**
```bash
pip install -e .
```
*(This installs all requirements and the `directml_tts` package to your system)*

Option 2: **Install with GUI Support (Optional)**
If you want to use the web interface:
```bash
pip install -e .[gui]
```

## Web Interface (GUI) & HuggingFace Spaces

Don't want to deal with code? Launch the colorful web interface immediately:

```bash
python app.py
```

This file is also fully compatible with **HuggingFace Spaces**! If you create a Space and upload this repository, `app.py` will trigger automatically, giving you a public voice synthesis app.

## API Usage (Integration)

Using it in your own Python files is this simple:

1. **Prepare a Voice Reference File**:
   You need a clean voice recording (preferably `.wav` format) of at least 5-10 seconds for the model to clone. Place it in the project folder (e.g., `voice.wav`) or provide your own path.

2. **Synthesize**:
```python
from directml_tts import synthesize

# Run it by providing text, output name, and reference audio!
synthesize(
    text="Hey there, the system is running smoothly, isn't it?", 
    output_path="out.wav", 
    voice_ref="voice.wav",
    language="en"
)
```

## Testing via Script

To verify your installation, you can run the test script:

```bash
python test.py
```

- If you have placed `voice.wav` in the directory, the script will read the text and output a result file named `output.wav`.

## Known Issues / Troubleshooting
- **`Critical Error: 'TTS' library not found!`**: Ensure the TTS library is installed by running `pip install TTS` or `pip install -e .`.
- **`Voice reference file missing`**: The reference file you provided in the `voice_ref` parameter (e.g., `voice.wav`) is not present in the directory. Place it next to your script.
- **`torch-directml not found or GPU not supported / Auto-Fallback...`**: If your graphics card is too old or you haven't installed `torch-directml`. The script will not break; it will continue to run your tasks on the CPU. Generation may be slower.

Enjoy!
"# xtts-directml-turbo" 
"# xtts-directml-turbo" 
