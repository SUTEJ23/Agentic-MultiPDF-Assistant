# Agentic-MultiPDF-Assistant

A stateful **Agentic RAG (Retrieval-Augmented Generation)** application built with **LangChain**, **LangGraph**, **Groq**, and **Streamlit**. Unlike traditional linear RAG pipelines, this assistant uses an autonomous AI agent equipped with custom retrieval tools and persistent conversation memory to answer complex queries across multiple uploaded PDF documents.

---

## 🚀 Key Features

* **Multi-PDF Ingestion:** Upload and process multiple PDF documents simultaneously via an interactive Streamlit interface.
* **Agentic Tool-Calling Architecture:** Uses LangChain's `create_agent` with a custom `@tool` (`retrieve_context`) so the LLM dynamically decides when and what to query from the knowledge base.
* **Stateful Conversation Memory:** Powered by LangGraph's `InMemorySaver` checkpointer (`thread_id`), allowing follow-up questions with full conversational context.
* **High-Speed Inference & Semantic Search:** Combines OpenAI's `text-embedding-3-large` embeddings with Groq's ultra-fast LLM inference (`openai/gpt-oss-20b`).
* **Smart Chunking:** Uses `RecursiveCharacterTextSplitter` (1000-character chunks with 200-character overlap) to preserve semantic context across page boundaries.

---

## 🛠️ Tech Stack

* **Frontend / UI:** Streamlit
* **Agent & Orchestration:** LangChain, LangGraph (`InMemorySaver`)
* **LLM Provider:** Groq (`ChatGroq`)
* **Embeddings:** OpenAI (`OpenAIEmbeddings - text-embedding-3-large`)
* **Vector Store:** `InMemoryVectorStore`
* **Document Loader:** `PyPDFDirectoryLoader`

---

## 🏗️ How It Works

```text
[Multiple PDFs] 
      │
      ▼
[PyPDFDirectoryLoader & RecursiveCharacterTextSplitter]
      │
      ▼
[OpenAI Embeddings (text-embedding-3-large)] ──► [InMemoryVectorStore]
                                                        ▲
                                                        │ (Tool Call: retrieve_context)
[User Query (Streamlit)] ──► [LangGraph Agent (ChatGroq + InMemorySaver)] ──► [Final Response]
```

1. **Document Processing:** Uploaded PDFs are saved locally, parsed, and split into overlapping text chunks.
2. **Vector Indexing:** Text chunks are converted into dense vector embeddings and indexed in an in-memory vector store.
3. **Agent Execution:** When a user asks a question, the agent invokes the `retrieve_context` tool to fetch the top-k (k=3) most relevant document chunks and synthesizes an accurate, context-grounded answer.

---

## ⚙️ Local Setup & Installation

### 1. Clone the Repository
```bash
git clone https://github.com
cd Agentic-MultiPDF-Assistant
```

### 2. Create and Activate a Virtual Environment
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS / Linux
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install streamlit python-dotenv langchain langchain-community langchain-text-splitters langchain-openai langchain-groq langgraph pypdf
```

### 4. Configure Environment Variables
Create a `.env` file in the root directory and add your API keys:
```env
OPENAI_API_KEY=your_openai_api_key_here
GROQ_API_KEY=your_groq_api_key_here
```

### 5. Run the Application
```bash
streamlit run app.py
```
*(Replace `app.py` with your Python script filename if different.)*

---

## 📂 Project Structure

```text
Agentic-MultiPDF-Assistant/
├── app.py               # Main Streamlit & LangGraph agent application
├── doc_files/           # Temporary storage for uploaded PDFs (git-ignored)
├── .env                 # API keys (git-ignored)
├── .gitignore           # Ignored files and directories
└── README.md            # Project documentation
```

---

## 🔮 Future Improvements

* Add persistent vector storage (e.g., Qdrant or FAISS) to retain indexes across server restarts.
* Display exact source PDF filenames and page numbers alongside answers.
* Support additional document formats (`.docx`, `.txt`, `.csv`).
