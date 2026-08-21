# 🎓 Smart College Assistant

A Streamlit chatbot that answers student questions about **academics**, **fees**, and **general topics** — powered by [LangGraph](https://github.com/langchain-ai/langgraph), [Groq](https://groq.com/) (Llama 3.3 70B), and Retrieval-Augmented Generation (RAG) over official college PDFs.

The assistant automatically classifies each query and routes it to the right knowledge source: the **Academic Curriculum Handbook**, the **Fee Structure document**, or the model's own general knowledge — then personalizes the answer based on the student's programme.

## ✨ Features

- **Smart query routing** — an LLM classifier tags every message as `academic`, `fee`, or `general` and sends it down the matching path.
- **RAG over official documents** — academic and fee questions are answered using context retrieved from the college's own PDFs via FAISS vector search, not hallucinated.
- **Programme-aware answers** — responses are tailored to the student's selected programme (CSE, ECE, or MEA).
- **Visual query badges** — each assistant reply is labeled (📘 Academic / 💰 Fee / 💬 General) so you can see how it was routed.
- **Persistent chat session** — conversation history is kept for the session, with a one-click clear option.
- **Cached resources** — embeddings, vector stores, and the compiled graph are cached so the app only builds them once per session.

## 🏗️ Architecture

```
                ┌──────────────┐
   User Query → │  Classifier  │
                └──────┬───────┘
                       │
        ┌──────────────┼──────────────┐
        ▼              ▼              ▼
 ┌─────────────┐ ┌─────────────┐ ┌──────────┐
 │ Academic RAG│ │  Fee RAG    │ │ General  │
 │ (FAISS)     │ │  (FAISS)    │ │ (LLM only)│
 └──────┬──────┘ └──────┬──────┘ └────┬─────┘
        └──────────────┼──────────────┘
                       ▼
                ┌──────────────┐
                │  Response    │
                │  Generator   │
                └──────────────┘
```

The pipeline is built as a [LangGraph](https://github.com/langchain-ai/langgraph) `StateGraph` with five nodes: `classifier`, `academic_rag`, `fee_rag`, `general`, and `response`.

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| UI | [Streamlit](https://streamlit.io/) |
| Orchestration | [LangGraph] |
| LLM | [Groq](https://groq.com/) — Llama 3.3 70B Versatile |
| Embeddings | HuggingFace `sentence-transformers/all-MiniLM-L6-v2` |
| Vector Store | [FAISS] |
| PDF Loading | LangChain `PyPDFLoader` |

## 📦 Prerequisites

- Python 3.10+
- A [Groq API key].

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
```

### 2. Create a virtual environment and install dependencies

```bash
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Add your environment variables

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key_here
```

### 4. Add the source documents

Place the following PDFs in the project root (or update the paths in the code):

- `IIITBH_Academic_Curriculum_2026.pdf`
- `IIITBH_BTech_Fee_Structures_AllBatches.pdf`

### 5. Run the app

```bash
streamlit run app.py
```

The app will be available at `http://localhost:8501`.

## 📁 Project Structure

```
.
├── app.py                                      # Main Streamlit + LangGraph application
├── IIITBH_Academic_Curriculum_2026.pdf         # Source doc for academic RAG
├── IIITBH_BTech_Fee_Structures_AllBatches.pdf  # Source doc for fee RAG
├── requirements.txt
├── .env                                        # API keys (not committed)
└── README.md
```

## 💡 Usage

1. Select your **programme** (CSE, ECE, or MEA) from the sidebar.
2. Type a question in the chat box, for example:
   - *"What is the minimum attendance required to sit for exams?"*
   - *"What's the late fee if I miss the payment deadline?"*
   - *"What's the weather like today?"* (routed to general knowledge)
3. The assistant classifies your question, retrieves relevant context if needed, and replies with a labeled, programme-aware answer.
4. Use **🗑️ Clear Chat** in the sidebar to reset the conversation.

## ⚠️ Notes & Limitations

- Answer quality depends on the content and structure of the source PDFs — malformed or scanned PDFs may retrieve poorly.
- The classifier is LLM-based, so misclassification is possible for ambiguous queries.
- Currently configured for a single institution's documents ; swap the PDF paths and prompts to adapt it to another college.

## 📄 License

This project is licensed under the [MIT License](LICENSE).
