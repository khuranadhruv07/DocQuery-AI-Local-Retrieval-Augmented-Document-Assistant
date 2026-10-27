# DocQuery AI — Local PDF RAG Assistant

A locally running AI assistant that lets you ask questions about multiple PDF documents and generates answers using the information retrieved from those documents.

The project uses **Retrieval-Augmented Generation (RAG)** with **LangChain**, **Ollama**, and **ChromaDB**. Rather than relying only on a language model's general knowledge, it retrieves relevant passages from your PDFs and supplies them as context for answering questions.

## Features

- **Multiple PDF support:** Load PDF files from a directory.
- **Document chunking:** Split PDF text into smaller, overlapping chunks for retrieval.
- **Semantic search:** Create vector embeddings and store document chunks in ChromaDB.
- **Multi-query retrieval:** Generate alternative versions of a question to help retrieve relevant passages.
- **Local language model:** Use Ollama to run the embedding model and chat model locally.
- **Context-grounded answers:** The prompt instructs the model to answer from retrieved context and say when there is not enough information.
- **Interactive terminal interface:** Ask multiple questions in one session.
- **Configurable settings:** Choose models, chunk size, overlap, and ChromaDB collection name.

## How It Works

1. **Load PDFs:** The application finds PDF files in the directory you provide.
2. **Extract and split text:** LangChain's PDF loader extracts the content, and a recursive text splitter divides it into chunks.
3. **Create embeddings:** Ollama converts the chunks into vector representations.
4. **Store vectors:** ChromaDB stores the chunks and their embeddings for similarity-based retrieval.
5. **Expand the question:** A multi-query retriever uses the chat model to generate alternative versions of the user's question.
6. **Retrieve context:** The retriever searches for relevant chunks from the indexed PDFs.
7. **Generate an answer:** The language model answers using the retrieved context.
8. **Continue chatting:** The user can ask another question or type `/exit` to close the session.

## Tech Stack

- **Python**
- **LangChain** — document loading, text splitting, retrieval, and RAG chain
- **Ollama** — local embedding and chat models
- **ChromaDB** — vector database
- **PyPDFLoader** — PDF text extraction
- **RecursiveCharacterTextSplitter** — document chunking

See [`requirements.txt`](requirements.txt) for the pinned Python dependencies.

## Project Structure

```text
.
├── main.py            # Command-line entry point and interactive question loop
├── rag_system.py      # PDF loading, vector database, retriever, and RAG chain
├── requirements.txt   # Python dependencies
└── PDFs/              # Example folder for your PDF documents (create this yourself)
```

> `PDFs/` is an example directory name. You can use any directory containing your PDF files.

## Prerequisites

Before running the project, install:

- Python compatible with the packages in `requirements.txt`
- [Ollama](https://ollama.com/) installed and running
- An Ollama chat model and embedding model downloaded locally

The default embedding model in the command-line application is `mxbai-embed-large`. The default chat model in `main.py` is `phi3`.

Download the models with:

```bash
ollama pull mxbai-embed-large
ollama pull phi3
```

If you choose different models, download those models and pass their names through the command-line options.

> **Note:** `rag_system.py` defines a different default chat model (`phi4:14b-q4_K_M`) when `PdfRagSystem` is instantiated directly. The `main.py` command-line default is `phi3` and overrides that default in normal command-line use.

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/khuranadhruv07/DocQuery-AI-Local-Retrieval-Augmented-Document-Assistant.git
cd DocQuery-AI-Local-Retrieval-Augmented-Document-Assistant
```

### 2. Create and activate a virtual environment (recommended)

**Windows (Command Prompt):**

```bat
python -m venv .venv
.venv\Scripts\activate
```

**Windows (PowerShell):**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Start Ollama

Make sure Ollama is installed and running. Depending on your operating system, it may run automatically after installation. Otherwise, start it using:

```bash
ollama serve
```

If Ollama is already running, you do not need to start a second server.

### 5. Prepare your PDFs

Create a directory and place the PDF files you want to query inside it. For example:

```text
project/
├── main.py
├── rag_system.py
├── requirements.txt
└── PDFs/
    ├── document1.pdf
    └── document2.pdf
```

## Usage

Run the program from the project directory:

```bash
python main.py --pdf-dir "./PDFs"
```

On Windows, you can also provide an absolute path:

```bat
python main.py --pdf-dir "C:\path\to\your\PDFs"
```

After initialization, type a question at the prompt:

```text
Enter your prompt: What are the main topics covered in these documents?

--- Answer ---
[The answer generated from the retrieved PDF context appears here.]
--------------
```

Ask additional questions in the same session. To exit, type:

```text
/exit
```

## Command-Line Options

| Option | Default in `main.py` | Description |
|---|---|---|
| `--pdf-dir` | Required | Directory containing PDF files |
| `--embed-model` | `mxbai-embed-large` | Ollama embedding model |
| `--llm-model` | `phi3` | Ollama chat model |
| `--chunk-size` | `1200` | Maximum chunk size used by the text splitter |
| `--chunk-overlap` | `300` | Overlap between adjacent text chunks |
| `--collection-name` | `multi-pdf-rag` | ChromaDB collection name |

For example, to change the chunk settings:

```bash
python main.py --pdf-dir "./PDFs" --chunk-size 1000 --chunk-overlap 200
```

To select different Ollama models:

```bash
python main.py --pdf-dir "./PDFs" --embed-model "mxbai-embed-large" --llm-model "phi3"
```

Use model names that are installed in Ollama.

## Configuration Notes

- **Chunk size:** Larger chunks preserve more surrounding context; smaller chunks can make retrieval more focused.
- **Chunk overlap:** Overlap helps preserve context across chunk boundaries. The overlap should be smaller than the chunk size.
- **Embedding model:** The same embedding model should be available whenever you build the vector database for your documents.
- **Chat model:** Answers depend on the selected model and the quality of the retrieved context.
- **PDF quality:** Text-based PDFs generally work best. Scanned PDFs may require OCR if they do not contain extractable text.

## Troubleshooting

**No PDF files found**
- Confirm that `--pdf-dir` points to the correct directory.
- Check that the directory contains files ending in `.pdf`.

**Ollama or model errors**
- Confirm Ollama is installed and running.
- Check installed models with `ollama list`.
- Pull a missing model with `ollama pull <model-name>`.

**Not enough information to answer**
- Try asking a more specific question.
- Confirm that the relevant information exists in the PDFs and can be extracted.
- Consider adjusting chunk size and overlap.

**Dependency installation errors**
- Use a virtual environment and a supported Python version.
- Review the error message to identify the package that failed to install.

## Current Scope and Limitations

- The current interface is a **command-line application**, not a web interface.
- PDFs are discovered from the directory supplied at startup.
- The vector database is created during application initialization; the code does not currently expose a separate persistent indexing or document-management workflow.
- Answer quality depends on PDF text extraction, retrieval relevance, and the selected Ollama models.
- The application is designed to ground answers in retrieved context, but generated answers should still be checked against the original documents when accuracy is important.

## Future Improvements

Potential extensions include:

- A web-based chat interface
- Source-page citations and clickable references
- Persistent vector storage and incremental document indexing
- Support for additional document formats
- Conversation history
- Automated evaluation of retrieval and answer quality

## License

No license is specified in the provided project files. Add a `LICENSE` file before distributing the project if you want to define how others may use, modify, or redistribute it.
