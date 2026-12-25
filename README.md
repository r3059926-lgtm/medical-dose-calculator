# 💊 MediCheck AI — Cyber-Health Multi-Drug Interaction Analyzer

An interactive AI-powered healthcare web application built with **Python**, **Streamlit**, **OpenFDA API**, and **Google Gemini AI** that scans multiple medications for potential drug interactions and explains clinical data in simple Hinglish.

🔗 **Live App:** [Click here to try MediCheck AI](https://streamlit.app)

## 🚀 Key Features
- **Multi-Drug Interaction Scanner:** Analyze 2 to 5 medications simultaneously to detect potential high-risk drug-to-drug interactions.
- **Real-Time OpenFDA Clinical Data:** Fetches official FDA drug warnings and interaction labels dynamically.
- **AI Smart Summary (Hinglish):** Uses Google Gemini AI to translate complex medical warnings into 5 easy-to-understand bullet points.
- **AI Pharmacy Assistant Chatbot:** Interactive chat assistant for follow-up queries on dosages, side effects, and precautions.
- **Downloadable Health Report:** Generates a clean `.txt` summary report of analyzed medicines and alerts.

## 🛠️ Tech Stack
- **Frontend & UI:** Streamlit, Custom CSS (Dark Cyber-Health Theme)
- **Backend & Logic:** Python (`requests`, `itertools`, `datetime`)
- **APIs & AI:** OpenFDA Drug Label API, Google GenAI SDK (`gemini-2.5-flash`)

## ⚠️ Disclaimer
This project is built for educational and awareness purposes only. Always consult a qualified healthcare professional before starting, stopping, or combining any medications.
