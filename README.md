# 💻 Laptop Support AI Assistant

An AI-powered laptop troubleshooting chatbot built using Streamlit and Groq LLaMA.

## 🚀 Features
- AI-based laptop issue diagnosis
- Hybrid RAG using FAISS vector search
- Chat history support
- Fallback to LLM knowledge when context is not relevant

## 🛠️ Tech Stack
- Streamlit
- Groq (LLaMA 3.1)
- Sentence Transformers
- FAISS
- NumPy

## 🔐 Environment Variables
Create an environment variable before running the app:

GROQ_API_KEY=your_groq_api_key

## ▶️ Run Locally
```bash
streamlit run app.py