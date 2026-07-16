# RAG PDF Question Answering System

A Retrieval-Augmented Generation (RAG) pipeline built using
**LangChain**, **ChromaDB**, **Sentence Transformers**, and **Groq
LLM**.

## ✨ Features

-   Load multiple PDF files recursively
-   Split documents into optimized chunks
-   Generate embeddings using `all-MiniLM-L6-v2`
-   Store embeddings in ChromaDB
-   Semantic similarity search
-   Answer questions using Groq LLM
-   Source citations and confidence scores
-   Query history and optional summarization

## 🛠️ Tech Stack

-   Python
-   LangChain
-   ChromaDB
-   Sentence Transformers
-   Groq API
-   PyPDF / PyMuPDF
-   dotenv

## 📂 Project Structure

``` text
project/
├── data/
│   ├── *.pdf
│   └── vector_store/
├── main.py
├── .env
├── requirements.txt
└── README.md
```

## 🚀 Installation

``` bash
git clone https://github.com/yourusername/rag-pdf-chatbot.git
cd rag-pdf-chatbot
python -m venv venv
```

Activate the environment:

Windows

``` bash
venv\Scripts\activate
```

Linux/macOS

``` bash
source venv/bin/activate
```

Install dependencies:

``` bash
pip install -r requirements.txt
```

## 🔑 Environment Variables

Create a `.env` file.

``` env
GROQ_API_KEY=your_groq_api_key
```

## ⚙️ Workflow

1.  Load PDFs
2.  Split into chunks
3.  Generate embeddings
4.  Store in ChromaDB
5.  Retrieve relevant context
6.  Generate answer with Groq LLM

## 🏗️ Architecture

``` text
PDFs
  │
  ▼
PDF Loader
  │
  ▼
Text Splitter
  │
  ▼
Embeddings
  │
  ▼
ChromaDB
  │
  ▼
Retriever
  │
  ▼
Groq LLM
  │
  ▼
Answer
```

## 📌 Example

``` python
result = rag_advanced(
    query="What is AI?",
    retriever=rag_retriever,
    llm=llm,
    top_k=3
)

print(result["answer"])
```

## 🔮 Future Improvements

-   Hybrid Search
-   Cross-Encoder Reranking
-   FastAPI Backend
-   Streamlit UI
-   Docker Support
-   Pinecone/FAISS support
-   OCR for scanned PDFs

## 📄 License

MIT License

## 👨‍💻 Author

**Nakshatra Joshi**

If you found this project useful, don't forget to ⭐ the repository!
