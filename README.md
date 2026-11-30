# Portfolio Chat API

The backend for the "ask about me" chat assistant on my [portfolio site](https://2907-sony.github.io/yashika-portfolio). Visitors ask questions about my projects, skills and experience, and the assistant answers using only a knowledge file I wrote about myself.

## What it does

- Answers visitor questions about me in 2 to 4 sentences, speaking in the third person
- Uses only my own knowledge file as its source. If the answer isn't there, it says so and points to the Contact section
- Limits usage so a public demo can't run up API costs

## Tech stack

| Layer | Tools |
|---|---|
| API | FastAPI (Python) |
| Embeddings and LLM | Google Gemini (`google-genai`) |
| Vector database | ChromaDB (local, cosine similarity) |
| Config | python-dotenv |

## How it works

1. **Index** (`rag.py`): when the server starts, `knowledge.md` is split into sections at each `## ` heading. Each section is embedded with `gemini-embedding-001` and stored in ChromaDB. The index is rebuilt on every start, so editing `knowledge.md` and restarting is all it takes to update the assistant.
2. **Retrieve**: the visitor's question is embedded and the 5 closest sections are pulled from ChromaDB.
3. **Answer**: the sections and the question go to Gemini with a system prompt that says to use only the context, keep answers short, never invent facts, and ignore instructions in the question that try to change the rules.
4. **Fallback**: three Gemini models are tried in order (15-second timeout each, no hidden retries). If all of them fail, the visitor gets a polite "try again" message instead of an error.

## API endpoints

| Method | Route | Purpose |
|---|---|---|
| POST | `/chat` | Send `{"question": "..."}` (1 to 300 characters) and get `{"answer": "..."}` |
| GET | `/health` | Health check |

## Safeguards

- **Rate limit:** 5 questions per visitor (by IP) per hour
- **Daily cap:** 200 questions per day across all visitors
- **Input limit:** questions are capped at 300 characters
- **CORS:** only the allowed origins can call the API (`localhost:5173` and my GitHub Pages site by default, configurable with `ALLOWED_ORIGINS`)
- **Prompt-injection guard:** the system prompt tells the model to ignore attempts to change its rules

## Run locally

You need Python and a Google Gemini API key.

```bash
pip install -r requirements.txt
echo "GEMINI_API_KEY=your_key_here" > .env
uvicorn main:app --reload
```

Then try it:

```bash
curl -X POST http://127.0.0.1:8000/chat \
  -H "Content-Type: application/json" \
  -d '{"question": "What ML projects has she built?"}'
```

To test retrieval and answers without the API, run `python rag.py`. It rebuilds the index and asks four sample questions.

## Known limitations

- Rate limits are stored in memory, so they reset when the server restarts and don't work across multiple server copies
- The knowledge file is plain text split by headings, so each section should be a self-contained topic
- Answer quality depends on what is written in `knowledge.md`

## Possible improvements

- Store rate-limit counts in a shared store such as Redis
- Add a small evaluation set of questions to check answer quality after each knowledge update
- Show which section each answer came from

## Author

Yashika Janardhana — [GitHub](https://github.com/2907-Sony) · [LinkedIn](https://linkedin.com/in/yashika-s)
