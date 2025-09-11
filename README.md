#  RAG Chat with C/C++ Code

A powerful Retrieval-Augmented Generation (RAG) assistant designed to answer natural language questions about large C/C++ codebases. It combines **CodeBERT-based embeddings**, **ChromaDB vector storage**, and **LLMs (Gemini 1.5 Flash & Cohere Command R+)** to deliver accurate and contextual responses — all wrapped in a friendly **Streamlit UI**.

---

## 🚀 Features


🔍 Natural Language Code Querying: Ask plain English questions about complex C/C++ projects like LPrint.

🧩 Syntax-Aware Chunking: Uses Tree-sitter and Clang AST parsers for accurate code structure parsing and function-level chunking.

🧬 CodeBERT Embeddings: Leverages pretrained CodeBERT with mean pooling for semantic vectorization of code.

🧠 ChromaDB Vector Store: Enables fast, scalable, and similarity-based retrieval.

🧠 Powerful LLMs: Supports Gemini 1.5 Flash and Cohere Command R+ for high-quality response generation.

📊 Metric-Based Evaluation: Built-in evaluation using:

BERTScore (semantic similarity)

BLEU (n-gram overlap)

ROUGE (recall-based overlap)

🧪 Side-by-Side Model Comparison: Test queries across both LLMs and compare outputs with metrics + user feedback.

💬 Feedback Logging: Stores user feedback and queries in feedback_log.json for iterative improvements.

---

## 🧰 Tech Stack

| Component          | Tool/Library                            |
|--------------------|------------------------------------------|
| UI                 | Streamlit                                |
| Backend API        | FastAPI                                  |
| Code Parsing       | Tree-sitter, Clang AST                   |
| Embedding Model    | CodeBERT + Mean Pooling                  |
| Vector DB          | ChromaDB                                 |
| LLMs               | Gemini 1.5 Flash, Cohere Command R+      |
| Evaluation         | BERTScore, BLEU, ROUGE (via 🤗 evaluate) |
| Logging            | JSON-based feedback logger               |

---

---

## 📊 Evaluation Metrics

| Metric     | Description                                           |
|------------|-------------------------------------------------------|
| **BERTScore** | Measures semantic similarity using contextual embeddings |
| **BLEU**       | Measures n-gram overlap between generated and reference |
| **ROUGE**      | Measures recall-oriented overlapping units         |

Implemented using the 🤗 `evaluate` library.

---

## 🧪 Model Comparison Mode

The tool allows you to:
- Input a natural language query
- View **side-by-side responses** from Gemini and Cohere
- See scores from BERTScore, BLEU, and ROUGE
- Submit feedback on which model you preferred  
All interactions and feedback are stored in feedback_log.json

## To run:
Backend: python -m backend.api or uvicorn backend.api:app --reload --host 127.0.0.1 --port 9000   
Frontend: streamlit run frontend/app.py

## 📷 Demo
To watch the full Demo, Click on the gif  
[![Demo](https://github.com/ShallenCrissle/RagChatwithCorCpp-Code/blob/main/assets/Demo.gif)](https://drive.google.com/file/d/1eqQWOv6JwpM81Eb-ieJfLJvnUiXIbLg9/view?usp=sharing)



















