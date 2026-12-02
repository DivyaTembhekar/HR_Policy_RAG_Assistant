# HR Policy Q&A Assistant (RAG)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DivyaTembhekar/HR-Policy-RAG-Assistant/blob/main/HR_Policy_RAG_Colab.ipynb)

A Retrieval-Augmented Generation (RAG) assistant that answers employee questions about HR policies in plain English. Every answer is grounded in the policy document and cites the **file name and page**. If the policy does not cover a question, the assistant says so and refers the user to HR instead of guessing.

## Problem
Employees struggle to find answers in long HR policy documents, and HR teams answer the same questions repeatedly.

## How it works
```
PDF -> text extraction -> overlapping chunks (800 chars, 150 overlap)
    -> Gemini embeddings -> ChromaDB (cosine similarity)
    -> retrieve top-k chunks -> Gemini answers using ONLY the retrieved text, with citations
```

## Tech stack
Python, Google Gemini API (embeddings and generation), ChromaDB, pypdf, pandas, Google Colab.

## Data
`Sample_Company_HR_Policy_Manual.pdf`: a 3-page **sample** HR policy manual for a fictional company (Apex Horizon Technologies) covering probation, notice period, working hours, leave, compensation, code of conduct, POSH and exit.

## Results

Retrieval was evaluated on 20 test questions. A "hit" means a retrieved chunk from the correct document contains the expected answer phrase.

| Chunk size | top-1 | top-2 | top-4 |
|---|---|---|---|
| 300 | 90% | 100% | 100% |
| 500 | 95% | 100% | 100% |
| 800 | 90% | 100% | 100% |
| 1200 | 95% | 100% | 100% |

- **100% hit rate (20/20)** with the top 2 chunks retrieved.
- Out-of-scope questions (for example, health insurance for parents) correctly return "I could not find this in the HR policies. Please contact HR."
- Retrieving only 1 chunk is weaker because some answers span two parts of the document.

## How to run
1. Get a free Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey).
2. Open `HR_Policy_RAG_Colab.ipynb` in Google Colab (use the badge above).
3. Add the key under **Secrets** (key icon, left panel) as `GEMINI_API_KEY` and enable notebook access.
4. Run all cells and upload `Sample_Company_HR_Policy_Manual.pdf` once when asked.

To run locally instead: `pip install -r requirements.txt` and set the `GEMINI_API_KEY` environment variable.

## Limitations
- Tested on one short document with 20 questions I wrote, so results show the approach works but not how it scales.
- The evaluation checks retrieval, not final answer quality (answers were reviewed manually on a sample).
- Fixed-size character chunking can cut words, and PDF tables are flattened to text.

## Future improvements
Sentence or section-aware chunking, larger multi-document tests, automated answer-quality evaluation, hybrid keyword and vector search, a Streamlit or Gradio chat interface, and conversation memory.

## Note
The policy document is fictional sample data. Do not upload confidential company policies or employee data.
