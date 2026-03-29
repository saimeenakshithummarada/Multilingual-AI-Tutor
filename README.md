# 🤖 Multilingual AI Tutor

## 📌 Overview
This project is a Multilingual AI Tutor that allows users to ask questions using text or voice in different languages such as English, Telugu, and Hindi. The system processes the query using an AI model and provides answers in the user's preferred language.

---

## 🚀 Features
- 🌍 Multilingual Support (English, Telugu, Hindi)
- 🎤 Voice Input (Speech to Text)
- 🔊 Voice Output (Text to Speech)
- 🧠 Learning Memory
- 📚 Tutor Mode (Concept Explanation)
- 📝 Quiz Mode (Question Generation)
- 💬 Multiple Chat Sessions

---

## 🛠️ Technologies Used
- Python
- Streamlit
- Ollama (Local LLM)
- deep-translator
- gTTS
- SpeechRecognition
- langdetect

---

## ⚙️ How It Works
1. User gives input (text or voice)
2. Language is detected
3. Input is translated to English
4. AI processes the question
5. Response is generated
6. Response is translated back
7. Voice output is given (optional)

---

## ▶️ How to Run
```bash
streamlit run app.py
