# 📄 Chat With Document (RAG Application)

A **Streamlit-based Retrieval-Augmented Generation (RAG)** application that allows users to **upload PDF documents and chat with them** using modern Large Language Models.

This project uses:
- **Groq LLMs (LLaMA 3.1)**
- **LangChain (stable version 0.1.x)**
- **FAISS** for vector similarity search
- **Local HuggingFace embeddings** (no API quota or billing issues)
- **Streamlit** for an interactive UI

---

## 🚀 Features

- Upload one or multiple PDF files
- Automatic document chunking and preprocessing
- Local vector embeddings (fast & free)
- Context-aware question answering
- View document similarity results
- Fast responses using Groq LLMs

---

## 🛠️ Tech Stack

- **Python 3.10+**
- **Streamlit**
- **LangChain**
- **Groq API**
- **FAISS**
- **Sentence-Transformers (HuggingFace)**

---

## 📂 Project Structure

```
Chat_With_Document/
│
├── app.py
├── requirements.txt
├── README.md
├── .env
├── uploaded_documents/
└── venv/
```

---

## 🔐 Prerequisites

- Python **3.10 or higher**
- A **Groq API key**

Get your Groq API key from:  
👉 https://console.groq.com/

---

## 🧪 Step 1: Create and Activate a Virtual Environment

### Windows
```bash
python -m venv venv
venv\Scripts\activate
```

### macOS / Linux
```bash
python3 -m venv venv
source venv/bin/activate
```

---

## 📦 Step 2: Install Dependencies

Ensure the virtual environment is activated, then run:

```bash
pip install -r requirements.txt
```

---

## 🧾 requirements.txt

```txt
streamlit

langchain==0.1.20
langchain-core==0.1.53
langchain-community==0.0.38
langchain-text-splitters==0.0.1

langchain-groq==0.1.3
groq

sentence-transformers
torch

faiss-cpu
pypdf
python-dotenv
```

---

## 🔑 Step 3: Configure Environment Variables

Create a `.env` file in the project root directory:

```env
GROQ_API_KEY=your_groq_api_key_here
```

⚠️ **Important:**  
Do NOT commit your `.env` file to GitHub or any public repository.

---

## ▶️ Step 4: Run the Application

```bash
streamlit run app.py
```

The app will open in your browser at:

```
http://localhost:8501
```

---

## 🧠 How the Application Works

1. User uploads PDF documents
2. Documents are split into manageable chunks
3. Chunks are embedded locally using HuggingFace models
4. FAISS stores vectors for efficient similarity search
5. Groq LLM generates answers using retrieved context only

---

## 🤖 Supported Groq Models

Recommended Groq models:

- `llama-3.1-8b-instant` — Fast & efficient
- `llama-3.1-70b-versatile` — Higher quality responses

---

## 🛑 Common Errors & Solutions

### ❌ Groq model decommissioned
✔ Use a currently supported Groq model.

### ❌ Google API quota exceeded
✔ This project uses **local embeddings**, no Google API required.

### ❌ Import or dependency errors
✔ Ensure all packages are installed using `requirements.txt`.

---

## 📌 Best Practices

- Always use a virtual environment
- Pin dependency versions
- Restart Streamlit after changing packages
- Clear Streamlit cache if needed:
```bash
streamlit cache clear
```

---

## 📈 Future Enhancements

- Chat history memory
- Streaming responses
- Persistent vector database
- Source document citations
- Docker & cloud deployment

---

## 📜 License

MIT License

---

## 🙌 Acknowledgements

- [LangChain](https://www.langchain.com/)
- [Groq](https://groq.com/)
- [Streamlit](https://streamlit.io/)
- [HuggingFace](https://huggingface.co/)
