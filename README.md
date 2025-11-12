## RAG News Demo

Small retrieval-augmented generation (RAG) prototype that loads `.txt` news articles, stores chunked embeddings in a persistent Chroma vector store, and answers user questions with OpenAI chat completions.

- `app.py`: end-to-end pipeline (load → chunk → embed → upsert → query → answer)
- `news_articles/`: sample corpus
- `chroma_persistent_storage/`: on-disk Chroma database
- `requirements.txt`: locked dependency list used for the virtual environment

### Prerequisites
- Python 3.11+ (matches the bundled `venv` but you can use any compatible interpreter)
- An OpenAI API key with access to `text-embedding-3-small` and `gpt-3.5-turbo` (or substitutes)

### Setup
1. Clone or copy the project folder.
2. (Optional) Create and activate a virtual environment:
   ```
   python -m venv .venv
   .venv\Scripts\activate
   ```
   The repository already contains `venv/`; you can reuse it by activating `venv\Scripts\activate` if preferred.
3. Install dependencies:
   ```
   pip install -r requirements.txt
   ```
4. Set the OpenAI API key (PowerShell example):
   ```
   $env:OPENAI_API_KEY = "sk-..."
   ```

### Running the pipeline
```
python app.py
```
The script will:
1. Load all `.txt` files in `news_articles/`.
2. Split each article into overlapping 1,000-character chunks.
3. Create embeddings via OpenAI and upsert them into the persistent Chroma collection `document_qa_collection`.
4. Issue a sample question (`"How often are sea changes happening now"`) and answer it with a short OpenAI chat completion.

Results print to the console. You can replace the question, modify the corpus, or integrate the functions into your own app.

### Customization tips
- **Change chunking**: adjust `chunk_size` and `chunk_overlap` in `split_text`.
- **Persist new data**: drop `chroma_persistent_storage/` if you want a fresh index.
- **Alternate models**: update the model names in `get_openai_embedding` and `generate_response`. Ensure the chosen models have compatible output dimensions.
- **Custom queries**: replace the sample question in `main()` or expose `query_documents` via an API/UI.

### Troubleshooting
- `Error code: 429 - insufficient_quota`: your OpenAI billing plan has run out of credit or rate limit headroom. Check the [OpenAI billing dashboard](https://platform.openai.com/account/billing) or switch to a different provider/model.
- Missing articles: ensure `.txt` files exist in `news_articles/`. Non-text formats are ignored.
- Encoding issues: `load_documents_from_directory` reads files as UTF-8.

### Next steps
- Wrap the pipeline in a FastAPI or Flask endpoint.
- Add feedback-driven re-ranking of retrieved passages.
- Add tests for chunking and persistence.


