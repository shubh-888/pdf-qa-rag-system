# 📄 RAG-Based Conversational PDF Chatbot

An AI-powered document question-answering application that enables users to upload PDF documents and interact with them using natural language. Built using **Retrieval-Augmented Generation (RAG)**, the application combines semantic search with Large Language Models (LLMs) to deliver accurate, context-aware responses from uploaded documents.

---

## 🚀 Features

* 📂 Upload and analyze one or multiple PDF documents
* 💬 Conversational chat interface with contextual memory
* 🔍 Retrieval-Augmented Generation (RAG) pipeline
* 🧠 Semantic search using Hugging Face embeddings
* 📑 Intelligent document chunking and indexing
* ⚡ High-speed inference powered by Groq LLM
* 📚 Context-aware answers with source-based retrieval
* 💻 Interactive and responsive Streamlit web interface

---

## 🛠️ Tech Stack

| Category             | Technologies                       |
| -------------------- | ---------------------------------- |
| Programming Language | Python                             |
| Framework            | Streamlit                          |
| LLM Framework        | LangChain                          |
| Vector Database      | ChromaDB                           |
| Embeddings           | Hugging Face Sentence Transformers |
| LLM                  | Groq API (Llama 3)                 |
| PDF Processing       | PyMuPDF, PyPDF                     |
| Version Control      | Git, GitHub                        |

---

## 📂 Project Structure

```text
pdf-qa-rag-system
│
├── app.py
├── requirements.txt
├── README.md
├── .gitignore
├── assets/
│   ├── homepage.png
│   └── chat.png
├── .streamlit/
│   └── secrets.toml
```

---

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/shubh-888/pdf-qa-rag-system.git
cd pdf-qa-rag-system
```

### Create Virtual Environment

```bash
python -m venv .venv
```

### Activate Environment

**Windows**

```bash
.venv\Scripts\activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Configure Environment Variables

Create:

```text
.streamlit/secrets.toml
```

Add your Hugging Face API Token:

```toml
HF_TOKEN="YOUR_HUGGINGFACE_TOKEN"
```

### Run the Application

```bash
streamlit run app.py
```

---

## 📸 Application Preview

### Home Page

<p align="center">
<img src="assets/homepage.png" width="900"/>
</p>

### Chat Interface

<p align="center">
<img src="assets/chat.png" width="900"/>
</p>

---

## ⚡ Workflow

1. Upload one or multiple PDF documents.
2. Extract text from uploaded PDFs.
3. Split documents into semantic chunks.
4. Generate vector embeddings using Hugging Face models.
5. Store embeddings in ChromaDB.
6. Retrieve the most relevant document chunks.
7. Generate context-aware responses using Groq LLM.
8. Display answers through an interactive chat interface.

---

## 🌟 Future Enhancements

* User Authentication
* Multi-Document Knowledge Base
* PDF Summarization
* Source Citation
* Chat History Export
* Voice-based Queries
* Cloud Deployment
* Dark/Light Theme Support

---

## 👨‍💻 About the Author

**Shubham Maddhesiya**

Passionate Software Developer with an interest in Artificial Intelligence, Retrieval-Augmented Generation (RAG), and Full-Stack Development. Focused on building scalable, user-centric applications using modern technologies.

* **GitHub:** https://github.com/shubh-888
* **LinkedIn:** https://www.linkedin.com/in/shubham-maddhesiya-bb0031314/

---

## ⭐ Support

If you found this project useful, please consider giving it a ⭐ on GitHub.

Contributions, suggestions, and feedback are always welcome!
