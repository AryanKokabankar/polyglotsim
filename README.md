# PolyglotSim — Speech-to-Speech Translation Pipeline

An NLP course project implementing a real-time speech-to-speech translation
system: **Automatic Speech Recognition (ASR) → Machine Translation (MT) →
Text-to-Speech (TTS)**. Supports multiple target languages (English, Spanish,
Hindi, Arabic, Chinese).

The pipeline uses OpenAI **Whisper** for ASR, Hugging Face **Transformers** for
translation, and **edge-tts** for speech synthesis.

## Notebooks

The project is organized as a sequence of notebooks in [`source/`](source/):

| Notebook | Purpose |
|----------|---------|
| `01_ASR.ipynb` | Speech recognition with Whisper |
| `02_MT.ipynb` | Machine translation with Transformers |
| `03_TTS.ipynb` | Text-to-speech synthesis (multi-language) |
| `04_ASR_to_MT.ipynb` | Chaining ASR output into MT |
| `05_Full_Pipeline.ipynb` | End-to-end ASR → MT → TTS |
| `06_RealTime_Prototype.ipynb` | Streaming / real-time prototype |
| `07_Evaluation.ipynb` | WER (jiwer) and BLEU (sacrebleu) evaluation |
| `08_Final_Demo_Notebook.ipynb` | Final demo |

Generated audio samples are in [`output/`](output/). Project write-ups
(`NLP Project Proposal.pdf`, `PolyglotSim.pdf`, `Presentation_NLP.pdf`) are at
the repository root.

## Setup

```bash
python -m venv venv
# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate

pip install -r requirements.txt
```

`openai-whisper` requires **ffmpeg** to be installed and on your PATH.
Real-time notebooks use `sounddevice`, which needs a working microphone /
audio output device.

## Usage

Launch Jupyter and run the notebooks in order:

```bash
jupyter notebook
```

Start with `01_ASR.ipynb` through `05_Full_Pipeline.ipynb` to understand each
stage, or jump straight to `08_Final_Demo_Notebook.ipynb` for the full demo.

## Notes

- Model weights (Whisper, translation models) are downloaded on first run and
  are intentionally **not** committed (see `.gitignore`).
