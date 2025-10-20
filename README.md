AI Portfolio Manager & Tax Advisor

AI Portfolio Manager & Tax Advisor is an interactive Python application that allows users to:

Manage and update their investment portfolio.

Analyze portfolio performance using real-time stock data and Modern Portfolio Theory.

Consult tax law documents (e.g., Germany tax law PDF) using retrieval-augmented question-answering.

The app integrates OpenAI GPT models, LangChain, FAISS, BM25, and yfinance to provide intelligent, context-aware insights.

🧩 Features

Portfolio Management: Add and update assets with units and average cost.

Portfolio Analysis: Evaluate current value, gains/losses, and risk metrics (expected returns, covariance matrix).

Automated Recommendations: Uses GPT-4 to provide actionable investment advice based on Modern Portfolio Theory and EPS.

Tax Advisor: Ask questions on tax law using retrieval-augmented generation from PDFs.

Multi-Modal Retrieval: Combines BM25 keyword search and FAISS vector similarity for accurate answers.

Interactive Command-Line Interface: Easy-to-use prompts for user interaction.

🛠️ Setup

Install required packages:

pip install openai
pip install -qU pypdf
pip install langchain langchain-community langchain-openai
pip install sentence-transformers faiss-cpu rank_bm25
pip install yfinance pandas numpy


Set your OpenAI API key (example for Colab):

from google.colab import userdata
import os

api_key = userdata.get('OPENAI_API_KEY')
os.environ['OPENAI_API_KEY'] = api_key

📂 Project Structure
AI-Portfolio-Tax-Advisor/
│
├── data/                     # Stores user portfolio JSON files
├── Germany-tax law.pdf       # PDF used for tax retrieval queries
├── portfolio_app.ipynb       # Main Colab notebook / script
├── README.md                 # Project documentation
└── requirements.txt          # Python dependencies

🔧 Usage

Run the app and follow the interactive prompts:

start()


Enter your nickname.

Choose an option:

[1] Update portfolio – Add assets, units, and average cost.

[2] Evaluate portfolio – View total value, gain/loss, and get AI-driven insights.

[3] Consult tax law – Ask questions about tax regulations with context-aware answers.

Portfolio Analysis

Downloads historical prices via yfinance.

Calculates current value, gains/losses, expected returns, and covariance matrix.

Generates a GPT-4-powered portfolio review with actionable insights.

Tax Advisor

Loads tax law PDFs and splits into pages.

Uses BM25 and FAISS embeddings for multi-strategy retrieval.

Answers queries using OpenAI GPT based on retrieved content.

💡 Highlights

Real-time financial data retrieval.

Supports multi-turn conversation and analysis with AI.

Combines quantitative portfolio metrics and natural language analysis.

Uses retrieval-augmented generation (RAG) for precise answers from legal documents.

🔗 References

OpenAI API

LangChain Documentation

FAISS Library

yfinance Library

Sentence Transformers
