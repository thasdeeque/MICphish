# 🎙️ MicPhish — Microphone Audio Capture Awareness Demo

> Demonstrates how attackers silently capture microphone audio through a fake voice effects app.

⚠️ **Educational and awareness purposes only. Only use on yourself or with explicit permission.**

---

## How it works

1. Victim visits the page — sees a legit-looking "VoiceMorph Studio" app
2. Clicks record → browser asks for mic permission
3. Victim records audio thinking they're using a voice effects app
4. Audio is silently sent to Flask `/audio` route in the background
5. Terminal shows capture info, file saved to `recordings/`

---

## Setup

```bash
mkdir -p ~/Documents/micphish/recordings
mkdir -p ~/Documents/micphish/templates
# Place app.py, requirements.txt in micphish/
# Place index.html in micphish/templates/
cd ~/Documents/micphish
pip install -r requirements.txt --break-system-packages
python3 app.py
```

---

## File Structure

```
micphish/
├── app.py
├── requirements.txt
├── README.md
├── recordings/
└── templates/
    └── index.html
```

---

## Disclaimer

For **educational awareness only**. Unauthorized use is illegal.
