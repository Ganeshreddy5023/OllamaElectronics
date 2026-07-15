# ⚡ Electronics RAG Chatbot using Ollama

An AI-powered Electronics Question Answering application built with **Streamlit**, **Ollama**, and **Retrieval-Augmented Generation (RAG)**.

The chatbot retrieves the most relevant electronics facts from a knowledge base and uses a Large Language Model (LLM) to generate accurate, context-aware responses.

---

## 🚀 Features

- 📚 Retrieval-Augmented Generation (RAG)
- 🤖 Local AI inference using Ollama
- ⚡ Electronics knowledge base
- 🔍 Semantic search using embeddings
- 💬 Interactive Streamlit interface
- 📊 Displays retrieved context with similarity scores

---

## 🛠️ Technologies Used

- Python
- Streamlit
- Ollama
- Llama 3.2
- BGE Embedding Model
- Cosine Similarity

---

## 📂 Project Structure

```
Electronics-RAG/
│
├── streamlit-app.py          # Main Streamlit application
├── electronics_facts.txt     # Electronics knowledge base
├── requirement.txt           # Python dependencies
└── README.md
```

---

## 📥 Installation

### Clone the repository

```bash
git clone https://github.com/yourusername/Electronics-RAG.git

cd Electronics-RAG
```

---

### Create a virtual environment

```bash
python -m venv .venv
```

Activate it

**Windows**

```bash
.venv\Scripts\activate
```

**Linux/Mac**

```bash
source .venv/bin/activate
```

---

### Install dependencies

```bash
pip install -r requirement.txt
```

---

## Install Ollama

Download and install Ollama from

https://ollama.com/download

---

## Pull Required Models

Embedding Model

```bash
ollama pull hf.co/CompendiumLabs/bge-base-en-v1.5-gguf
```

Language Model

```bash
ollama pull hf.co/bartowski/Llama-3.2-1B-Instruct-GGUF
```

---

## ▶️ Run the Application

```bash
streamlit run streamlit-app.py
```

The application will open in your browser.

---

## 💡 Example Questions

- What is a resistor?
- Explain a capacitor.
- What is Ohm's Law?
- What is a transistor?
- What is the function of a diode?
- What is PCB?
- Explain AC and DC current.
- What is a microcontroller?
- What is a MOSFET?
- What is soldering?

---

## 🧠 How It Works

1. Load the electronics dataset.
2. Generate embeddings using the BGE embedding model.
3. Store embeddings in an in-memory vector database.
4. Convert the user's question into an embedding.
5. Retrieve the most relevant electronics facts using cosine similarity.
6. Pass the retrieved context to the Llama language model.
7. Generate a context-aware answer.

---

## 📦 Requirements

- Python 3.11+
- Ollama
- Streamlit
- NumPy
- Pandas
- Matplotlib

---

## Future Improvements

- PDF document support
- FAISS vector database
- Chat history
- Voice input
- Image-based electronics component recognition
- Larger electronics dataset
- Multi-document retrieval

---

## Author

**Ganesh Reddy**

Built using **Python**, **Streamlit**, **Ollama**, and **Retrieval-Augmented Generation (RAG)**.
