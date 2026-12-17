# Local AI Desktop Agent

A voice-controlled desktop assistant for Windows. You say what you want, and it works out the steps and does them for you: opening apps, searching the web, navigating windows and clicking on screen.

Reasoning and screen understanding run on local models through [Ollama](https://ollama.com/), so no paid API key is needed.

**Demo:** [watch it in action](https://youtu.be/NxtjLGnwLZc)

## How it works

1. **Listen.** Speech is turned into text with the `SpeechRecognition` library (Google Web Speech, so this step needs an internet connection). It reacts to the wake word "jarvis", and a local model also checks whether speech without the wake word was meant for it.
2. **Understand.** A local language model (`deepseek-r1:1.5b`) decides whether the request is a question, a common task or a multi-step desktop task.
3. **Plan.** For desktop tasks, the model breaks the request into steps and returns them as JSON.
4. **See.** A local vision model (`llava:7b`) reads screenshots to find windows, fields and buttons. Tesseract OCR is used for reading text on screen.
5. **Act.** Each step is carried out with `pyautogui`, `pywinauto` and `uiautomation` for desktop apps, or with Selenium for the browser.
6. **Respond.** Answers are spoken back with `pyttsx3`, with an animated on-screen ring while it speaks.

## Requirements

- Windows 10 or 11
- Python 3.10 or newer
- A microphone and speakers
- [Ollama](https://ollama.com/download)
- [Tesseract OCR](https://github.com/UB-Mannheim/tesseract/wiki), installed to `C:\Program Files\Tesseract-OCR`
- Google Chrome, for web tasks
- Enough RAM or VRAM to run a 7B model (about 8 GB)

## Setup

```bash
git clone https://github.com/kunal-104/Jarvis.git
cd Jarvis
pip install -r requirements.txt
```

Download the two models:

```bash
ollama pull deepseek-r1:1.5b
ollama pull llava:7b
```

## Run

```bash
python main.py
```

Wait for the greeting, then say "jarvis" followed by a command, for example:

- "jarvis open Chrome and search for weather in Delhi"
- "jarvis open File Explorer"
- "jarvis what is the capital of Japan"

Say "exit" or "stop" to close it.

## Status

This is a working prototype. The whole assistant currently lives in `main.py`; splitting it into modules (listener, planner, vision, actions) is the next step.
