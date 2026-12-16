# Financial Regulatory Intelligence Assistant using RAG

[![CI](https://github.com/Kaluvabanodhay/Financial-Regulatory-Intelligence-Assistant-using-RAG/actions/workflows/ci.yml/badge.svg)](https://github.com/Kaluvabanodhay/Financial-Regulatory-Intelligence-Assistant-using-RAG/actions/workflows/ci.yml)

A chatbot that answers questions about RBI regulations for NBFCs (Non-Banking Financial Companies). It searches the RBI Master Direction document, finds the relevant sections and uses Google Gemini to write an answer based on them, along with the source excerpts.

![Chat screen](chatbot_answer_1768837755881.png)

## Features

- Answers questions using only the content of the RBI Master Direction
- Shows the source excerpts and page numbers used for each answer
- Streamlit web interface, a command line demo and a FastAPI REST API
- Pre-built FAISS index included, so it works without re-processing the PDF
- Evaluation with LangSmith using questions from the RBI NBFC FAQ
- Docker support

## How it works

1. The RBI Master Direction PDF is split into chunks of about 1000 characters (200 overlap).
2. Each chunk is converted to an embedding with Google `text-embedding-004` and stored in a FAISS index.
3. When a question is asked, the 4 most similar chunks are retrieved.
4. The question and the retrieved chunks are sent to Gemini 2.5 Flash, which writes the answer.
5. The answer is shown with the chunks it was based on.

## Tech stack

- Python, LangChain
- Google Gemini 2.5 Flash and text-embedding-004
- FAISS for vector search
- Streamlit, FastAPI
- LangSmith for evaluation
- Docker, GitHub Actions

## Project structure

```
src/rbi_nbfc_chatbot/
  chains/        RAG chain and retriever
  utils/         PDF loading, chunking and index building
  api/           FastAPI server
  evals/         LangSmith evaluation
src/evals/       Script to build the evaluation dataset from the RBI FAQ
streamlit_app.py Web interface
data/            RBI PDF and the FAISS index
examples/        CLI, API and FAQ demos
tests/           Tests
docs/            More detailed documentation
```

## Running locally

You need Python 3.10 or newer and a Google Gemini API key from [Google AI Studio](https://aistudio.google.com/app/apikey).

```bash
git clone https://github.com/Kaluvabanodhay/Financial-Regulatory-Intelligence-Assistant-using-RAG.git
cd Financial-Regulatory-Intelligence-Assistant-using-RAG
pip install -r requirements.txt
```

Copy `.env.example` to `.env` and add your key:

```
GOOGLE_API_KEY=your_api_key
```

Start the web app:

```bash
streamlit run streamlit_app.py
```

Then open http://localhost:8501.

Other ways to use it:

- Command line: `python examples/demo_interactive.py`
- REST API: `python examples/demo_api.py` (docs at http://localhost:8000/docs)

To rebuild the FAISS index from the PDF: `python scripts/rebuild_vectorstore.py`

## Docker

```bash
docker build -t rbi-bot .
docker run -p 8501:8501 --env-file .env rbi-bot
```

## Tests

```bash
pytest
```

Tests that call the Gemini API are skipped if `GOOGLE_API_KEY` is not set.

## License

For educational and demonstration purposes.
