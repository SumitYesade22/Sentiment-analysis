# Sentiment Analysis: Product Review Intelligence

Finds what customers like and dislike in each aspect of a product, and how that changes over time, without a ready-made labelled dataset.

**Plan:** hand-label a small test set, label training reviews with an LLM, train a transformer on those labels and show the trends on a dashboard. Details are in [ARCHITECTURE.md](ARCHITECTURE.md).

**Data:** Amazon Reviews 2023 (McAuley Lab): headphones, smartphones, smartwatches, Bluetooth speakers and tablets. The data files are not stored in this repository.

## Progress

| Step | Status | Notebook |
|---|---|---|
| Collect the data | Done: 4,812,623 reviews | `notebooks/01_get_data.ipynb` |
| Clean the data | Done: 4,664,907 reviews kept | `notebooks/02_clean.ipynb` |
| Explore the data | Next | |
| Label, train, evaluate, dashboard | Planned | |

## Run it

Python 3.12.

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

Run `01_get_data.ipynb` first (set `TEST = False` for the full data; Kaggle is much faster). Put `products.parquet` and the reviews file in `data/interim/full`, naming the reviews file so that it matches `reviews_*.parquet`. Then run `02_clean.ipynb`.
