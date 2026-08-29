# ITWW AI Chatbot Prototype

An interactive enterprise AI Chatbot prototype built using Streamlit and the Google GenAI SDK.

## Features
- **Model:** Powered by `gemini-2.5-flash` with error fallback mechanisms.
- **Guardrails:** Guardrails for prompt injection, sensitive data protection, and business logic defense.
- **Smart Handling:** Handles out-of-scope queries, broad requests, and multilingual prompts (English & Dutch).
- **Handoff System:** Supports human consultation routing and follow-up requests.

## How to Run Locally

1. Clone the repository:
   ```bash
   git clone [https://github.com/pakizaaamir7-oss/ITWW-AI-Chatbot-Prototype.git](https://github.com/pakizaaamir7-oss/ITWW-AI-Chatbot-Prototype.git)
   2. Install dependencies:
   pip install -r requirements.txt
   3. Run the Streamlit app:
   streamlit run appBot.py
