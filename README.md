# 🔬 ResearchMind — Multi-Agent Research System

A powerful **multi-agent AI pipeline** that automatically searches the web, scrapes content, writes a structured research report, and critically reviews it — all powered by **LangChain** + **Groq (Llama 3.3 70B)** + **Tavily Search**.

---

## 🚀 Features

| Agent / Chain | Role |
|---|---|
| 🔍 **Search Agent** | Queries Tavily to gather recent, relevant web results |
| 📄 **Reader Agent** | Picks the best URL and scrapes deep content from it |
| ✍️ **Writer Chain** | Drafts a full, structured research report (Intro → Findings → Conclusion → Sources) |
| 🧐 **Critic Chain** | Reviews the report, scores it and highlights strengths & areas to improve |

- Beautiful **Streamlit UI** with dark-mode glassmorphism design
- Downloadable Markdown report
- CLI pipeline mode via `pipeline.py`

---

## 🗂️ Project Structure

```
Multi-agent-research-system/
│
├── app.py            # Streamlit web UI
├── agents.py         # Agent & chain definitions (Search, Reader, Writer, Critic)
├── tools.py          # LangChain tools (web_search, scrape_url)
├── pipeline.py       # CLI pipeline runner
├── requirements.txt  # Python dependencies
├── .env              # API keys (NOT committed)
└── .gitignore
```

---

## ⚙️ Setup & Installation

### 1. Clone the repository
```bash
git clone <your-repo-url>
cd Multi-agent-research-system
```

### 2. Create a virtual environment
```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure API keys

Create a `.env` file in the project root:
```env
GROQ_API_KEY=your_groq_api_key_here
TAVILY_API_KEY=your_tavily_api_key_here
```

- Get your **Groq API key** → [console.groq.com](https://console.groq.com)
- Get your **Tavily API key** → [tavily.com](https://tavily.com)

---

## ▶️ Running the App

### Streamlit Web UI (recommended)
```bash
streamlit run app.py
```
Then open your browser at `http://localhost:8501`

### CLI Pipeline Mode
```bash
python pipeline.py
```
Enter a topic when prompted and the full pipeline runs in your terminal.

---

## 🧠 How It Works

```
User Input (topic)
       │
       ▼
 [Search Agent] ──► Tavily web search → top 5 results
       │
       ▼
 [Reader Agent] ──► Scrapes best URL → deep content
       │
       ▼
 [Writer Chain] ──► Drafts research report (Markdown)
       │
       ▼
 [Critic Chain] ──► Scores & reviews the report
       │
       ▼
  Final Output (UI display + downloadable .md)
```

---

## 🛠️ Tech Stack

- **LangChain** — Agent orchestration & prompt chaining
- **Groq Cloud** (`llama-3.3-70b-versatile`) — Fast LLM inference
- **Tavily** — Real-time web search API
- **BeautifulSoup4** — HTML parsing & content extraction
- **Streamlit** — Interactive web UI
- **python-dotenv** — Environment variable management

---

## 📋 Requirements

See [`requirements.txt`](requirements.txt) for the full dependency list.

Python **3.10+** is recommended.

---

## 📄 License

MIT License — feel free to use, modify and distribute.

---

> Built with ❤️ using LangChain multi-agent pipeline
