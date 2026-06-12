# 🧠 LangGraph AI Tutor

An AI-powered tutoring application built using LangGraph, LangChain, and Ollama. The system processes a user's question through a graph-based workflow and generates beginner-friendly explanations using a local Large Language Model (LLM).

## 🚀 Features

* Graph-based AI workflow
* Shared state management with LangGraph
* Local LLM inference using Ollama
* Beginner-friendly AI explanations
* Fully offline execution
* Modular and extensible architecture

## 🛠 Tech Stack

* Python
* LangGraph
* LangChain
* Ollama
* Llama 3

## 🏗 Architecture

```text
User Question
      │
      ▼
Question Enhancement
      │
      ▼
AI Tutor
      │
      ▼
Generated Answer
```

## 📂 Project Structure

```text
langgraph-ai-tutor/
│
├── common.py
├── ai_tutor_graph.py
├── requirements.txt
└── README.md
```

## ⚙️ Installation

```bash
git clone https://github.com/Akshitha-Mothkur/Q-A-LangGraph.git

cd langgraph-ai-tutor

pip install -r requirements.txt
```

Start Ollama:

```bash
ollama serve
```

Pull the model:

```bash
ollama pull llama3
```

Run the project:

```bash
python ai_tutor_graph.py
```

## 💡 Example

**Input**

```text
What is LangChain?
```

**Output**

```text
LangChain is a framework that helps developers build
applications powered by Large Language Models (LLMs).
It provides tools for prompts, chains, memory,
agents, and integrations.
```

## 🎯 Key Concepts Demonstrated

* LangGraph Workflows
* State Management
* LLM Orchestration
* Prompt Engineering
* Local AI Development

## 🔮 Future Enhancements

* Multi-agent workflows
* RAG pipelines
* Chat memory
* Tool calling
* Document Q&A
* Web search integration

## 📜 License

MIT License
