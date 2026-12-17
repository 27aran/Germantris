# Germantris 🧠

A German take on Google's *Semantris*: a word association game in the browser, powered by a fine-tuned Sentence Transformer.

You see a stack of German words and one of them is highlighted. Type a word that is associated with it. The model ranks every word on the field by semantic similarity to your input, and if the highlighted word ends up in the top 4, those words are cleared.

## How to play

1. The game starts with 10 words; one of them is the **target**.
2. Type an associated word and press Enter. Words that start with the target (or that the target starts with) don't count.
3. The model ranks all words on the field by cosine similarity to your input.
   - **Hit:** the target is in the top 4. The top 4 words are removed, 3 new words are added and a new target is chosen. Points depend on the target's rank: 40 / 30 / 20 / 10.
   - **Miss:** one new word is added.
4. After 4 hits the pace picks up: a new word drops in every 2 seconds.
5. The game is over when 14 words are on the field.

## ML approach

### Model
- **Base model:** [`sentence-transformers/all-MiniLM-L6-v2`](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2) (384-dimensional embeddings, 22.7M parameters)
- **Fine-tuned model:** [`27aran/germantris-model`](https://huggingface.co/27aran/germantris-model) on Hugging Face

### Dataset
~700 hand-made German word pairs with similarity scores between 0 and 1 (e.g. `Hund – Welpe – 0.95`), rescaled to [-1, 1] for training.

Split: 80% train / 10% validation / 10% test (`random_state=42`).

### Training
- Loss: `CosineSimilarityLoss`
- 50 epochs, learning rate 2e-5, batch size 16, 100 warmup steps

### Results
Spearman correlation between model similarity and the manual scores on the test split (70 pairs):

| Model | Spearman ρ |
|---|---|
| all-MiniLM-L6-v2 (base) | 0.09 |
| Fine-tuned | 0.27 |

Fine-tuning tripled the correlation, but the absolute value is still low. The main reason is most likely the base model: `all-MiniLM-L6-v2` was trained on English text, so its German word embeddings are weak to begin with (in early experiments *Katze* was closer to *Auto* than to *Hund*). See [Limitations](#limitations) and [Next steps](#next-steps).

### Why a Sentence Transformer and not FastText?
FastText has good German word vectors but is hard to fine-tune for a specific task. Sentence Transformers can be fine-tuned directly on word pairs, which lets the model learn what counts as "associated" in this game.

## Tech stack
- **ML:** Python, PyTorch, Sentence Transformers, scikit-learn, SciPy
- **Backend:** FastAPI, uvicorn (also serves the frontend)
- **Frontend:** HTML, CSS, vanilla JavaScript
- **Deployment:** Docker

## Quick start with Docker

```bash
git clone https://github.com/27aran/Germantris
cd Germantris
docker-compose up
```

Then open **http://localhost:8000**. The fine-tuned model is downloaded from Hugging Face on first start.

## Local setup

```bash
git clone https://github.com/27aran/Germantris
cd Germantris
python -m venv .venv
# Windows: .venv\Scripts\activate   |   macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn backend.main:app --reload
```

Then open **http://localhost:8000**.

By default the model is loaded from Hugging Face (`27aran/germantris-model`). To use a model you trained yourself, set `MODEL_PATH`:

```bash
# macOS/Linux
MODEL_PATH=model/finetuned-model uvicorn backend.main:app --reload
```
```powershell
# Windows PowerShell
$env:MODEL_PATH="model/finetuned-model"; uvicorn backend.main:app --reload
```

### Train and evaluate the model yourself

```bash
python src/train.py      # fine-tunes the base model, saves to model/finetuned-model
python src/evaluate.py   # Spearman correlation on the test split
```

## Project structure

```
Germantris/
├── backend/
│   └── main.py          # FastAPI app: /new_round, /guess, /add_word + serves the frontend
├── src/
│   ├── game.py          # game logic (Germantris class)
│   ├── dataset.py       # loads and splits the word pairs
│   ├── train.py         # fine-tuning
│   └── evaluate.py      # Spearman evaluation
├── frontend/            # index.html, style.css, script.js
├── data/
│   ├── training_pairs.json   # ~700 labeled word pairs
│   └── wordlist.txt          # words used in the game
├── notebooks/           # embedding exploration (t-SNE, similarity checks)
├── docs/notes.md        # observations during development
├── Dockerfile
└── docker-compose.yml
```

## Limitations
- The base model is English-only, which caps the quality of German word similarity.
- The dataset is small (~700 pairs) and labeled by one person; the test split has only 70 pairs, so the Spearman values are noisy.
- The validation split is created but not yet used for early stopping or model selection; 50 epochs on 560 pairs may overfit.
- The word list currently has about 100 words, so rounds start to repeat.

## Next steps
- Fine-tune a multilingual base model (e.g. `paraphrase-multilingual-MiniLM-L12-v2`) and compare it with the current model.
- Use the validation split for early stopping.
- Grow the dataset and the word list.

## Author
Built by [Aran Moradi](https://github.com/27aran)

## License
MIT