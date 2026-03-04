# 🧠 Streaming RAG Chatbot with Pinecone, LangChain & Llama 3

A **Retrieval-Augmented Generation (RAG)** chatbot that answers questions from custom documents using **Pinecone vector database**, **LangChain retrieval pipelines**, and a **quantized Llama-3.2-3B model** running locally.

The system supports **streaming responses, reranking, multi-query retrieval, and conversational memory**, enabling more accurate and context-aware responses.

---

# 🚀 Features

* 📄 **Document ingestion**

  * Loads **PDF and TXT files** from a folder
  * Automatically extracts and processes text

* ✂️ **Intelligent chunking**

  * Uses `RecursiveCharacterTextSplitter`
  * Maintains context with overlapping chunks

* 🧠 **Semantic embeddings**

  * Uses **BAAI/bge-small-en-v1.5**
  * Efficient 384-dimension embeddings

* 🌲 **Vector database**

  * Stores embeddings in **Pinecone**
  * Enables fast semantic search

* 🔍 **Advanced retrieval pipeline**

  * MultiQueryRetriever (query expansion)
  * Cross-encoder reranking
  * Context compression

* 💬 **Conversational memory**

  * Redis-based persistent chat history
  * Maintains conversation context

* ⚡ **Streaming responses**

  * Token-by-token streaming with `TextIteratorStreamer`

* 🦙 **Local LLM**

  * Quantized **Llama-3.2-3B-Instruct**
  * Runs efficiently with **4-bit quantization**

---

# 🏗️ System Architecture

```
User Query
    │
    ▼
Conversation Memory (Redis)
    │
    ▼
MultiQuery Retriever
    │
    ▼
Pinecone Vector Search
    │
    ▼
Cross-Encoder Reranker
    │
    ▼
Context Compression
    │
    ▼
Prompt Construction
    │
    ▼
Llama-3.2-3B (4-bit)
    │
    ▼
Streaming Response
```

---

# 🛠️ Tech Stack

### LLM

* Llama-3.2-3B-Instruct
* HuggingFace Transformers
* BitsAndBytes (4-bit quantization)

### Retrieval & RAG

* LangChain
* Pinecone Vector Database
* BGE Embeddings
* Cross-Encoder Reranker

### Infrastructure

* Redis (conversation memory)
* Python
* Google Colab (GPU runtime)

---

# 📂 Project Structure

```
project/
│
├── files/                 # Input documents (PDF / TXT)
├── rag_chatbot.ipynb     # Main notebook
├── README.md
```

---

# ⚙️ Installation

Install dependencies:

```bash
pip install \
torch \
transformers \
accelerate \
bitsandbytes \
pinecone \
langchain \
langchain-community \
langchain-core \
langchain-huggingface \
langchain_pinecone \
sentence-transformers \
pypdf \
redis \
python-dotenv
```

---
# 📄 Adding Documents

Place your files inside:

```
files/
```

Supported formats:

```
PDF
TXT
```

The system automatically loads and indexes them.

---

# ▶️ Run the Chatbot

Start the chat loop:

```
chat()
```

Example interaction:

```
You: What is reinforcement learning?

Bot: Reinforcement learning is a machine learning paradigm...
```

---

# ⚡ Performance Notes

Typical response time:

```
15-20 seconds
```

Pipeline latency comes from:

* MultiQueryRetriever
* Cross-Encoder reranking
* LLM generation

Reducing `max_new_tokens` or disabling MultiQueryRetriever can reduce latency.

---
# 🔮 Future Improvements

Possible upgrades:

* Hybrid search (dense + BM25)
* Parent document retrieval
* Semantic chunking
* RAG evaluation with RAGAS
* Web interface (Gradio / Streamlit)
* Long-term memory via vector store

---

# 📚 References

* LangChain documentation
* Pinecone vector database
* HuggingFace Transformers
* BAAI embedding models

---
## 👨‍💻 Author

Abhijith Babu
Passionate about ML & AI 🚀

📌 GitHub: [https://github.com/AbhijithBabu12]

📌 LinkedIn: [https://www.linkedin.com/in/abhijith-babu-856170201/]
