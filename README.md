🗣️ Speech Toolkit

A lightweight, modular toolkit for speech processing, voice analysis, and AI-powered audio applications.
Easily perform tasks like speech recognition, feature extraction, and audio visualization using simple, flexible APIs.

🚀 Features

✅ Speech-to-Text (ASR) using pretrained models
✅ Text-to-Speech (TTS) generation
✅ Voice activity detection (VAD)
✅ Spectrogram and MFCC extraction
✅ Emotion or speaker classification
✅ GPU acceleration support (PyTorch / TensorFlow backend)
✅ CLI and Python API

# Clone the repository
git clone https://github.com/your-username/speech-toolkit.git
cd speech-toolkit

# Install dependencies
pip install -r requirements.txt
from speech_toolkit import SpeechRecognizer, FeatureExtractor

# Load speech recognizer
recognizer = SpeechRecognizer(model_name="whisper-small")

# Transcribe an audio file
text = recognizer.transcribe("audio_sample.wav")
print("Transcription:", text)

# Extract MFCC features
extractor = FeatureExtractor()
mfcc = extractor.mfcc("audio_sample.wav")
print(mfcc.shape)

🧑‍💻 Contributing

Contributions are welcome!
Please fork the repo and submit a pull request, or open an issue to discuss improvements.
🪪 License

MIT License © 2025 — Maintained by info@aidriven.lives

⭐ Support

If you find this useful, please star ⭐ the repo to help others discover it!
Issues and feature requests are always welcome.
