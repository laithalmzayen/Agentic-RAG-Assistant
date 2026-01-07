# Agentic RAG Assistant 🤖🔍

An intelligent AI agent built with **LangChain** and **OpenAI** that goes beyond traditional RAG. This assistant can autonomously decide whether to retrieve information from local PDF documents or perform a real-time web search to provide the most accurate and up-to-date answers.

## 🌟 Features
- **Smart Routing:** The agent analyzes the user's query and chooses the best tool (Local Vector Store vs. Web Search).
- **Real-time Web Search:** Integrated with **Tavily API** to fetch the latest information from the internet.
- **Document Intelligence:** Processes and indexes PDF files using **ChromaDB** for efficient context retrieval.
- **Autonomous Reasoning:** Uses OpenAI's LLMs to reason through complex tasks and multi-step queries.

## 🛠️ Tech Stack
- **Framework:** LangChain
- **LLM:** OpenAI (GPT models)
- **Search Engine:** Tavily Search API
- **Vector Database:** ChromaDB
- **Languages:** Python (Jupyter Notebook)

## 🚀 How it Works
1. **Document Loading:** PDF files are loaded and split into optimized chunks.
2. **Embedding & Storage:** Text chunks are converted into embeddings and stored in ChromaDB.
3. **Agent Setup:** A LangChain agent is initialized with tools for both local retrieval and external web search.
4. **Execution:** The agent receives a prompt, "thinks" about the required source, and executes the retrieval.

## ⚙️ Quick Start
1. Clone the repository.
2. Install dependencies:
   ```bash
   pip install langchain langchain-openai langchain-community tavily-python chromadb pypdf
