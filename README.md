# AIAgent

Small Flask service for retrieval-augmented question answering over documents.
Files are chunked, embedded with an Ollama embedding model, stored in a local
Chroma collection, and queried through a LangChain multi-query chain backed by
a local Ollama chat model.

## What it does

`app.py` exposes two endpoints and listens on `0.0.0.0:8080` with `debug=True`:

- `POST /embed` - expects a multipart upload in the `file` field. The file is
  saved under `TEMP_FOLDER`, loaded and split, embedded with
  `OllamaEmbeddings`, added to the Chroma collection and persisted; the
  temporary file is then deleted. `src/embed.py` only accepts the extensions
  `pdf` and `mobi`.
- `POST /query` - expects JSON with a `query` key. `src/query.py` builds a
  `MultiQueryRetriever` (five paraphrases of the question), retrieves context,
  and answers with the instruction to use only that context.

## Layout

- `app.py` - Flask application and routes.
- `src/embed.py` - upload validation, `UnstructuredPDFLoader` /
  `UnstructuredFileLoader`, `RecursiveCharacterTextSplitter` (chunk size 7500,
  overlap 100), Chroma persistence.
- `src/get_vector_db.py` - `OllamaEmbeddings` plus `Chroma`, with
  `persist_directory` from `CHROMA_PATH`.
- `src/query.py` - `ChatOllama`, prompt templates, `MultiQueryRetriever` and
  the retrieval chain.
- `.env` - present but empty; `.idea/` - IDE project files.

## Requirements

There is no `requirements.txt`, `Pipfile`, `setup.py` or other dependency
manifest in the repository. The packages imported by the source are:

- `flask`, `python-dotenv`, `werkzeug`
- `langchain`, `langchain-community`, `langchain-text-splitters`
- `chromadb` (used through `langchain_community.vectorstores.Chroma`)
- `multipart` (imported in `src/embed.py`)

An Ollama server is required, with the embedding model `nomic-embed-text` and a
chat model (`mistral` by default) available.

## Configuration

Defaults are read through `os.getenv`:

| Variable | Default |
| --- | --- |
| `TEMP_FOLDER` | `./_temp` |
| `CHROMA_PATH` | `chroma` |
| `COLLECTION_NAME` | `local-rag` |
| `TEXT_EMBEDDING_MODEL` | `nomic-embed-text` |
| `LLM_MODEL` | `mistral` |

## Build / Run

No build steps or dependency pins are documented in the repository. With the
packages above installed and Ollama running, `app.py` is started directly:

```sh
python app.py
```

## Tests

None. The repository contains no test files.

## Status / Notes

- `load_and_split_data` in `src/embed.py` takes a parameter named
  `import_file_path` but computes
  `file_type = os.path.splitext(file_path)[1].lower()`. `file_path` is not a
  local name; it refers to the module-level `from multipart import file_path`
  imported at the top of the file. Even when that import resolves, the
  comparison against `'pdf'` / `'mobi'` would not match the leading dot
  produced by `splitext` (`.pdf`), so no loader branch is reachable.
- The repository has no license file.
