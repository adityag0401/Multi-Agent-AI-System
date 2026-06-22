# 🤖 Multi Agent AI Research System

An AI-powered research assistant that uses **multiple AI agents** to automate web research, content extraction, report generation, and evaluation.

The system follows an agent-based pipeline where each agent performs a specialized task and collaborates to produce a structured research report.

---

## 🚀 Features

- 🔎 **Search Agent**
  - Uses Tavily API to find relevant and recent information.

- 🌐 **Reader Agent**
  - Scrapes useful web pages and extracts clean content.

- ✍️ **Writer Agent**
  - Generates structured research reports using LLMs.

- 🧐 **Critic Agent**
  - Reviews reports and provides feedback.

- 🛠️ Custom LangChain tools integration.

---

## 🏗️ Workflow

```
User Topic
    |
    v
Search Agent
    |
    v
Reader Agent
    |
    v
Writer Agent
    |
    v
Critic Agent
    |
    v
Final Report
```

---

## 🛠️ Tech Stack

- Python
- LangChain
- Mistral AI (`mistral-small-2506`)
- Tavily Search API
- BeautifulSoup
- Requests
- python-dotenv

---

## 📂 Project Structure

```
Multi-Agent-AI-System/

├── agents.py       # AI agents and chains
├── tools.py        # Custom tools
├── pipeline.py     # Agent workflow
├── requirements.txt
└── README.md
```

---

## ⚙️ Setup

Clone the repository:

```bash
git clone <repository-url>
cd Multi-Agent-AI-System
```

Create environment:

```bash
python -m venv venv
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create `.env`:

```
MISTRAL_API_KEY=your_key
TAVILY_API_KEY=your_key
```

---

## ▶️ Run

```bash
python pipeline.py
```

Enter a topic and the agents will generate a research report.

---

## 🔮 Future Improvements

- Add LangGraph workflow
- Add RAG with vector database
- Add Streamlit interface
- Add memory support

---

## Author

**Aditya Gupta**  
AI/ML | Generative AI | Agentic AI
