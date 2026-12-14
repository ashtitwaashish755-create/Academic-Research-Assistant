# 🎓 Academic Research Assistant | Agentic AI, RAG & LangGraph

An intelligent Academic Research Assistant built using **Python, LangChain, LangGraph, Google Gemini, and Retrieval-Augmented Generation (RAG)**. The system answers general questions, retrieves relevant information from academic research papers, performs web-based research, and executes tools through a human-in-the-loop approval mechanism.

The project demonstrates how LLM-powered applications can be structured into modular, stateful workflows using LangGraph, combining document retrieval, conditional routing, tool calling, parallel execution, and persistent conversation memory.

---

## 🚀 Project Overview

The Academic Research Assistant is designed to provide context-aware answers to academic and research-related questions.

Instead of relying entirely on an LLM's pretrained knowledge, the system uses different processing paths depending on the user's query.

It intelligently classifies incoming queries and routes them to the appropriate workflow:

- **Direct Response:** Handles general questions using Google Gemini.
- **RAG-Based Research:** Retrieves relevant information from an academic research paper and generates context-grounded answers.
- **Web-Based Research:** Performs web searches and combines retrieved information with independent LLM analysis.
- **Tool Execution:** Supports mathematical calculations, word counting, and date/time queries with human approval before execution.

The application uses LangGraph to coordinate these operations through a stateful graph architecture.

## ✨ Key Features

### 1. Retrieval-Augmented Generation (RAG)
- Loads academic research papers in PDF format using PyPDFLoader.
- Extracts and splits documents into manageable text chunks.
- Generates semantic embeddings using Hugging Face Sentence Transformers.
- Stores document embeddings in a Chroma vector database.
- Retrieves the most relevant document chunks using similarity search.
- Generates context-aware responses using Google Gemini.

### 2. Intelligent Query Classification
Uses an LLM-based classification mechanism to identify the type of incoming query.

The system categorizes queries into three routes:

- `direct_response`
- `rag_response`
- `web_search_response`

LangGraph conditional edges determine which workflow should handle the query.

### 3. Agentic Workflow with LangGraph
Implements modular graph-based workflows using LangGraph.

- Defines shared state using TypedDict.
- Uses individual nodes for query processing, classification, retrieval, and response generation.
- Implements conditional routing between different workflows.
- Integrates a dedicated research subgraph into the main graph.
- Uses graph-based orchestration to manage multi-step execution.

### 4. Web-Based Research with Parallel Execution
Implements parallel processing using LangGraph to improve research workflow efficiency.

Two independent operations execute concurrently:

- Web search using DuckDuckGo.
- Independent LLM-based analysis.

Their outputs are combined through a synthesis node to generate a consolidated research response.

The implementation also includes a separate demonstration of parallel PDF, web, and analysis branches using fan-out, fan-in, and reducers.

### 5. Tool Calling
Integrates custom Python tools with Google Gemini.

Available tools:

| Tool | Functionality |
|---|---|
| Calculator | Addition, subtraction, multiplication, and division |
| Word Counter | Counts words in the provided text |
| Date & Time | Retrieves the current date and time |

The LLM can identify when a tool is required and generate the corresponding tool call.

### 6. Human-in-the-Loop (HITL) Approval
Implements human supervision using LangGraph's `interrupt()` mechanism.

- Pauses execution when the LLM requests a tool.
- Displays the requested tool and its arguments.
- Waits for explicit human approval or rejection.
- Executes the tool only after approval.
- Prevents execution when the request is rejected.

This introduces a human-controlled execution layer into the agentic workflow.

### 7. Persistent Conversation Memory
Implements conversation-state persistence using LangGraph's SQLite checkpointer.

- Stores conversation state using SQLite.
- Maintains conversation history through message-state management.
- Uses thread IDs to distinguish independent conversations.
- Supports resuming interrupted workflows.
- Retains previous conversational context across multiple interactions.

### 8. LangSmith Integration
Includes optional LangSmith tracing for monitoring and debugging LLM application workflows.

It can be enabled through environment variables to inspect execution traces and troubleshoot workflow behaviour.

---

## 🏗️ System Architecture

The application follows a graph-based architecture in which incoming queries are processed, classified, and routed to specialized workflows.

### Main Workflow

```mermaid
flowchart TD
    A([User Query]) --> B[Process Query]
    B --> C[Classify Query]

    C -->|General Question| D[Direct Response]
    C -->|Academic Paper Question| E[RAG Research Subgraph]
    C -->|Current Research Query| F[Parallel Research Workflow]

    D --> G[Tool-Capable LLM Response]
    G --> H{Tool Requested?}

    H -->|No| I([Final Response])
    H -->|Yes| J[Human Approval]

    J -->|Approved| K[Execute Tool]
    J -->|Rejected| I

    K --> G
    E --> I
    F --> I
```

### RAG Pipeline

```mermaid
flowchart TD
    A[Academic Research PDF] --> B[PyPDFLoader]
    B --> C[Text Extraction]
    C --> D[Text Chunking]
    D --> E[Hugging Face Embeddings]
    E --> F[(Chroma Vector Database)]
    G[User Research Query] --> H[Similarity Search]
    F --> H
    H --> I[Relevant Document Chunks]
    I --> J[Context + Question]
    J --> K[Google Gemini LLM]
    K --> L[Context-Grounded Answer]
```

### Parallel Research Workflow

```mermaid
flowchart TD
    A([Research Query]) --> B[Parallel Execution]

    B --> C[DuckDuckGo Web Search]
    B --> D[Independent LLM Analysis]

    C --> E[Combine Research Results]
    D --> E

    E --> F[Google Gemini Synthesis]
    F --> G([Final Research Response])
```

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| LLM | Google Gemini |
| LLM Framework | LangChain |
| Agentic Framework | LangGraph |
| Embedding Model | Sentence Transformers (all-MiniLM-L6-v2) |
| Vector Database | ChromaDB |
| Document Processing | PyPDFLoader |
| Text Splitting | RecursiveCharacterTextSplitter |
| Web Search | DuckDuckGo (DDGS) |
| State Persistence | SQLite |
| Observability | LangSmith |
| Development Environment | Jupyter Notebook |

---

## 📂 Project Structure

```text
Academic-Research-Assistant/
│
├── Academic_Research_Assistant_Final.ipynb
│
├── Attention Is All You Need.pdf
│
├── research_assistant_checkpoints.sqlite
│
└── README.md
```

**Note:** The PDF is the source document used by the RAG pipeline. The SQLite database is generated during execution to persist workflow checkpoints.

---

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
```

```bash
cd Academic-Research-Assistant
```

### 2. Install Dependencies

```bash
pip install -U langgraph langchain langchain-core langchain-google-genai langchain-community langchain-text-splitters langchain-huggingface chromadb sentence-transformers pypdf ddgs langgraph-checkpoint-sqlite langsmith python-dotenv
```

### 3. Configure Google Gemini API Key

Obtain a Google Gemini API key and configure it as an environment variable.

**Windows PowerShell:**

```powershell
$env:GOOGLE_API_KEY="your_google_api_key"
```

Alternatively, create a `.env` file:

```env
GOOGLE_API_KEY=your_google_api_key
```

Never upload your API key or `.env` file to GitHub.

### 4. Add the Research Paper

Place the following PDF in the notebook's working directory:

```text
Attention Is All You Need.pdf
```

Alternatively, update the PDF path in the document loader section.

### 5. Run the Notebook

Open the notebook in Jupyter Notebook or JupyterLab:

```bash
jupyter notebook Academic_Research_Assistant_Final.ipynb
```

Execute the notebook cells sequentially.

**Important:** Some demonstration cells intentionally pause for human approval. Resume the interrupted graph using `Command(resume="approved")` or `Command(resume="rejected")` in the corresponding thread.

---

## 🧠 Core Concepts Demonstrated

This project demonstrates practical implementation of several important AI/ML and Generative AI concepts:

- Retrieval-Augmented Generation (RAG)
- Semantic Search and Vector Embeddings
- Document Loading and Text Chunking
- Prompt Engineering
- LLM-Based Query Classification
- LangChain Expression Language (LCEL)
- LangGraph State Management
- Conditional Graph Routing
- Agentic Tool Calling
- Human-in-the-Loop (HITL)
- Graph Subgraphs
- Parallel Execution (Fan-out/Fan-in)
- Reducers and State Aggregation
- SQLite Checkpointing
- Conversation Persistence
- LLM Observability with LangSmith

---

## 🔮 Future Improvements

Potential extensions to make the application more capable and production-ready:

- Develop a Streamlit or FastAPI-based user interface.
- Support uploading multiple academic research papers dynamically.
- Implement document metadata filtering.
- Introduce hybrid search combining semantic and keyword retrieval.
- Add reranking for improved retrieval relevance.
- Implement citation generation with document page references.
- Introduce RAG evaluation using metrics such as faithfulness and answer relevance.
- Add authentication and user-specific conversation management.
- Improve error handling, logging, and API usage monitoring.

---

## 🎯 Project Objective

The primary objective of this project is to demonstrate how Large Language Models, Retrieval-Augmented Generation, and agentic workflow orchestration can be integrated to build an intelligent research assistant.

It combines document-grounded question answering, web-based research, custom tool execution, human supervision, and persistent conversational state within a modular LangGraph architecture.

---

**Developed using Python, LangChain, LangGraph, Google Gemini, and ChromaDB.**