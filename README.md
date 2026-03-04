# Simple Semantic Search

A minimal semantic search project built in Python using sentence embeddings and nearest-neighbor retrieval.

This project:
- loads a text dataset (`ag_news`)
- converts documents into dense vector embeddings with `sentence-transformers`
- builds a cosine-similarity search index with `scikit-learn`
- returns the most semantically similar documents for a user query

## Project Structure

```text
simple-semantic-search/
  main.ipynb        # End-to-end semantic search workflow
```

## How It Works

1. Load a subset of the AG News dataset (`train[:1000]`).
2. Encode each document using `all-MiniLM-L6-v2`.
3. Fit a `NearestNeighbors` index with cosine distance.
4. Encode an input query and retrieve top-k similar documents.

## Requirements

- Python 3.9+ (3.10 recommended)
- Conda (Anaconda or Miniconda)
- Internet connection (first run only, to download dataset/model)

Python libraries used:
- `sentence-transformers`
- `datasets`
- `scikit-learn`
- `jupyter`
- `torch` (installed automatically with `sentence-transformers`, but can be installed explicitly)

## Setup With Conda

Create and activate a Conda environment:

```bash
conda create -n semantic-search python=3.10 -y
conda activate semantic-search
```

Install dependencies:

```bash
pip install sentence-transformers datasets scikit-learn jupyter torch
```

## Run the Project

Start Jupyter Notebook:

```bash
jupyter notebook
```

Then open `main.ipynb` and run cells from top to bottom.

## Usage Example

The notebook includes a `semantic_search(query, top_k=3)` function.

Example queries:
- `Wall street and stock market trends`
- `Space exploration and rocket launches`

## Key Concepts

- **Semantic search**: finds results by meaning, not exact keyword overlap.
- **Embeddings**: dense numeric vectors that represent text semantics.
- **Cosine similarity**: measures how close two vectors are in direction.
- **Nearest neighbors**: retrieves the most similar vectors to a query vector.

## Notes

- On first execution, Hugging Face model/data files are downloaded and cached locally.
- Current notebook uses only the first 1000 training samples for speed.
- For better quality in real projects, increase dataset size and consider stronger models.

## Customization Ideas

- Replace `ag_news` with your own dataset.
- Change model: e.g., `all-mpnet-base-v2`.
- Persist embeddings/index to disk for faster startup.
- Add a simple API (FastAPI/Flask) or web UI.

## Troubleshooting

- If `ModuleNotFoundError` appears, verify you installed packages in the active Conda environment.
- If Jupyter does not see your environment, run:

```bash
python -m ipykernel install --user --name semantic-search --display-name "Python (semantic-search)"
```

- If downloads fail, check firewall/proxy settings and internet access.

## License

Add your preferred license (for example, MIT) before publishing.
