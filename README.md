# 🤖 JARVIS AI Voice Assistant System

An intelligent, voice-controlled personal assistant inspired by JARVIS from Iron Man — built in Python. This project has **two independent modules**:

1. **JARVIS CLI Voice Assistant** — a command-line assistant that listens to spoken commands and performs tasks like opening apps, playing music, searching Wikipedia, and more.
2. **Multilingual AI Assistant** — a web-based assistant powered by **Google Gemini 2.5 Flash** with a **Streamlit** frontend, responding in both text and audio.

![Architecture Diagram](architecture.jpg)

---

## ✨ Features

### Module 1 — JARVIS CLI Voice Assistant
- Voice-based command recognition (Google Speech API)
- Offline text-to-speech using `pyttsx3` (SAPI5)
- Tells the time, cracks jokes, searches Wikipedia
- Opens apps: Calculator, Notepad, Command Prompt
- Opens websites: Google, Facebook, YouTube search, Google Calendar
- Plays random local music files
- Structured logging to `logs/application.log`

### Module 2 — Multilingual AI Assistant
- Streamlit web UI
- Voice input via microphone
- AI-powered responses using Google Gemini 2.5 Flash
- Text-to-speech responses via gTTS
- In-browser audio playback and download

---

## 🗂️ Project Structure

```
JARVIS-System/
│
├── main.py                         # Module 1: JARVIS CLI Voice Assistant
├── requirements.txt                # Dependencies for Module 1
├── architecture.jpg                # System architecture diagram
├── music/                          # Local music files for playback
├── logs/                           # Application log files
│
└── Multilingual AI Assistant/      # Module 2: Web-based AI Assistant
    ├── main.py                     # Streamlit app with Gemini integration
    ├── requirements.txt            # Dependencies for Module 2
    └── logs/                       # Application log files
```

---

## 🛠️ Tech Stack

| Category               | Technology                              |
|------------------------|------------------------------------------|
| Language                | Python 3.8+                             |
| Speech Recognition      | SpeechRecognition, PyAudio, Google Speech API |
| Text-to-Speech          | pyttsx3 (SAPI5), gTTS                   |
| AI / LLM                | Google Generative AI (Gemini 2.5 Flash) |
| Web Framework           | Streamlit                               |
| Knowledge Base          | Wikipedia API                           |
| System Automation       | subprocess, os, webbrowser              |
| Logging                 | Python `logging` module                 |

---

## ✅ Prerequisites

- **OS:** Windows 10/11 (SAPI5 is required for Module 1's offline TTS)
- **Python:** 3.8 or higher
- **Hardware:** Microphone and speakers
- **Internet connection:** required for Google Speech API, Wikipedia, Gemini AI, and gTTS
- A **Google Gemini API key** ([get one here](https://ai.google.dev/))

---

## 🚀 Installation & Setup

```bash
# 1. Clone the repository
git clone <repository-url>
cd JARVIS-System

# 2. Create and activate a virtual environment
python -m venv venv
venv\Scripts\activate

# 3. Install dependencies for Module 1
pip install -r requirements.txt

# 4. Run Module 1 — JARVIS CLI Assistant
python main.py

# 5. Install dependencies for Module 2
pip install -r "Multilingual AI Assistant/requirements.txt"

# 6. Run Module 2 — Multilingual AI Assistant
streamlit run "Multilingual AI Assistant/main.py"
```

### 🔑 Setting up your Gemini API key

Module 2 requires a Gemini API key. **Do not hardcode it in the source file.** Instead:

1. Create a `.env` file in the `Multilingual AI Assistant/` folder:
   ```
   GEMINI_API_KEY=your_api_key_here
   ```
2. Load it in `main.py`:
   ```python
   import os
   from dotenv import load_dotenv

   load_dotenv()
   genai.configure(api_key=os.getenv("GEMINI_API_KEY"))
   ```
3. Add `python-dotenv` to `requirements.txt`.

The `.env` file is already excluded via `.gitignore`, so your key will never be pushed to GitHub.

---

## 📝 Logging

Both modules log to `logs/application.log` using the format:

```
[ %(asctime)s ] %(name)s - %(levelname)s - %(message)s
```

Logs capture speech recognition errors, exceptions, and general application events.

---

## 🔮 Future Enhancements

- [ ] Multi-language voice recognition and TTS support
- [ ] Wake word detection ("Hey JARVIS")
- [ ] Desktop GUI (Tkinter/PyQt)
- [ ] Smart home integration (MQTT / Home Assistant)
- [ ] Conversation memory / multi-turn context
- [ ] Task scheduling and reminders
- [ ] Email & messaging via voice commands
- [ ] Weather API integration
- [ ] Unit testing with pytest

---

## ⚠️ Known Limitations

- Module 1 depends on Windows SAPI5 and won't run offline-TTS on macOS/Linux without modification.
- Both modules require an active internet connection for speech recognition.
- Gemini API usage is subject to Google's rate limits and pricing.

---

## 📄 License

This project is open-source. Add your preferred license (e.g. MIT) here.

---

## 🙌 Author

Built by **Bappy**.
