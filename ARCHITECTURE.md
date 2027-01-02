# Product Review Intelligence: architecture

Agreed plan as of 31 December 2026. This is the reference for the project. Update it whenever a decision changes.

## 1. Goal

A company has many product reviews but no labels. The system finds what customers like and dislike in each aspect of a product, and how that changes over time.

In one line: one LLM labels a reference set, another labels the training data, a small model learns from those labels, and a dashboard shows the insights.

## 2. Flow

```
Amazon Reviews 2023 (Hugging Face)
  -> collect five product types            (Kaggle)
  -> clean, explore, split                 (laptop, DuckDB)
  -> AI-labelled reference set: dev + test
  -> OpenAI labels 10-20k training reviews (prompt tuned on reference dev)
  -> train baselines and DeBERTa           (Kaggle GPU)
  -> evaluate once on the hidden reference test
  -> DeBERTa labels the remaining reviews
  -> monthly aspect trends -> Neon -> Streamlit dashboard on Azure
  -> live review box: predict, save, update the dashboard
```

## 3. Data

Source: `McAuley-Lab/Amazon-Reviews-2023` on Hugging Face. It covers May 1996 to September 2023. Its license is not yet confirmed, so raw data is never committed or re-uploaded.

| Product type | Source file | Use |
|---|---|---|
| Headphones and earbuds | Electronics | Train and test |
| Smartphones | Cell_Phones_and_Accessories | Train and test |
| Smartwatches | Electronics | Train and test |
| Bluetooth speakers | Electronics | Train and test |
| Tablets | Electronics | Test only: the unseen category |

Review fields kept: `review_id`, `parent_asin`, `asin`, `user_id`, `rating`, `title`, `text`, `timestamp` (milliseconds), `helpful_vote`, `verified_purchase`.

Product fields kept: `parent_asin`, `product_type`, `product_title`, `brand`, `category_path`, `price`, `average_rating`, `rating_number`.

`parent_asin` joins reviews to products.

Folders: `data/interim` (filtered raw), `data/processed` (clean), `data/gold` (reference labels). All of `data/` is ignored by Git.

### Cleaning
- Remove duplicates, empty reviews and HTML tags such as `<br />`.
- Remove accessories that slipped into a product type (the test run found a headphone cable).
- Keep the original wording. No lowercasing or stopword removal.
- Keep a unique `review_id` for every review.

## 4. Labels

Each aspect has one of four classes: `0` not mentioned, `1` negative, `2` neutral or mixed, `3` positive. An aspect that does not apply to a product type is stored as `-100` and skipped in training and scoring.

13 aspects, agreed after the EDA. Noise cancellation is counted under sound, and water resistance under build / durability.

| Aspect | Headphones | Phones | Watches | Speakers | Tablets |
|---|---|---|---|---|---|
| battery | yes | yes | yes | yes | yes |
| build / durability | yes | yes | yes | yes | yes |
| price / value | yes | yes | yes | yes | yes |
| connectivity | yes | yes | yes | yes | yes |
| ease of use | yes | yes | yes | yes | yes |
| service / returns | yes | yes | yes | yes | yes |
| sound | yes | no | no | yes | no |
| comfort | yes | no | yes | no | no |
| display | no | yes | yes | no | yes |
| camera | no | yes | no | no | yes |
| performance | no | yes | no | no | yes |
| tracking accuracy | no | no | yes | no | no |
| mic / calls | yes | yes | no | yes | no |

An overall sentiment column (negative, neutral, positive) is also planned.

Star rating is never a label or a model input. It is used only to choose reviews and as a sanity check.

### Reference set
Labelled by Claude, an AI model, not by a human. It is never called gold or human-labelled, and scores on it measure agreement with these labels, not true accuracy.

| Set | Size | Use |
|---|---|---|
| test | 1,000 random, 200 per type including tablets | final scores, used once |
| dev | 200 random plus 101 picked for rare aspects | improve the labelling prompt |

- The rules are in `docs/labelling_rules.md` and are used for both the reference labels and the OpenAI prompt.
- Star rating is hidden while labelling.
- The test sets are never used to improve the prompt or the model.

### LLM labelling
- OpenAI API with about $4.50 of credit. The model is `gpt-6-luna` with reasoning effort `low`, sent through the Batch API.
- Order: test on reference dev, improve the prompt, then label the training set.
- Output is structured JSON. Each review is labelled once.
- Labelling about 1,000 reviews twice to check consistency: planned, not done yet.
- Broken output and invalid labels are removed.
- Done: 14,010 reviews labelled for about $0.88. On the 301 dev reviews the average aspect macro-F1 against the reference labels is 0.84.

## 5. Splits and imbalance

- Split before any balancing, by product and time, so nothing leaks into the tests.
- Training set: all star ratings, with a bigger share of 1-3 star reviews and a similar number from each category.
- Validation and test keep the natural mix.
- If classes are still uneven: class weights, focal loss, threshold tuning.
- SMOTE only as an experiment on the TF-IDF baseline.

## 6. Models

| Model | Purpose |
|---|---|
| TF-IDF + logistic regression | Baseline |
| BiLSTM (PyTorch) | Deep learning baseline |
| DeBERTa-v3 or ModernBERT | Main model |

- One shared encoder with one output head per aspect, for all categories.
- The category is part of the input: `Category: headphones. Review: ...`
- Loss: cross entropy per aspect with `ignore_index=-100`.

### Evaluation
- Macro-F1, and F1 and recall for each class and aspect. Not accuracy alone.
- Compare the baselines, DeBERTa and the OpenAI model on F1, speed and cost.

### Experiments
- Imbalance methods against the natural mix.
- Learning curve: how much training data is enough.
- Sarcasm training: does it help.
- Unseen category: tablets.
- Optional: one category-only model against the shared model.

## 7. Trends and dashboard

- DeBERTa labels the remaining reviews in batches. If this is too slow, sample a fixed maximum per product per month.
- Trends use percentages by month, category, brand, product and aspect, with a minimum review count.
- Sudden drops are flagged, with the reviews behind them.
- The data ends in September 2023, and the dashboard says so.

### Reasons behind each sentiment
For every aspect that is mentioned, the labeller also returns a short reason: 2 to 6 words copied from the review, such as "drains in 2 hours". A reason that is not found in the review is dropped.

- The model learns the labels first. Highlighting the reason words is added after that works.
- The same words appear in the live review box and are counted, with similar phrases grouped, as the top issues on the dashboard.
- If highlighting is not ready, the dashboard shows the sentence that contains the aspect keyword.
- Longer output makes labelling cost more, which was checked on the dev reviews first.

### Live review box
The user picks category, brand and product and types a review. DeBERTa predicts the aspects, the row is saved, and the dashboard updates.

- Live reviews have their own section and an include or exclude switch.
- Saving is behind a login.

### Neon (PostgreSQL) tables

| Table | Content | Changes |
|---|---|---|
| `aspect_trends` | Monthly counts from Amazon reviews | Uploaded once |
| `sample_reviews` | Example reviews to show | Uploaded once |
| `live_reviews` | Reviews typed in the live box | One row per review |

### Deployment
Streamlit, Docker, Azure Container Apps (student credit). The model is converted to ONNX to save memory. FastAPI serves the model. Set an Azure budget alert.

## 8. Rules

- Secrets stay in `.env`, never in Git or chat.
- Trained model weights are not uploaded or committed: OpenAI's terms allow classifiers trained on its output only if they are not distributed or made commercially available. Check the current terms before opening the live box to everyone.
- Findings come from visible notebook code.
- Notebooks: short pandas code, 2-3 simple bullets after each code block.
- No `#` comments in code. Docstrings are fine.

## 9. Phases and status

| Phase | Work | Status |
|---|---|---|
| 1. Data | Setup, collect, clean, explore | Done |
| 2. Reference set | Split, labelling rules, reference labels | Done |
| 3. LLM labelling | Prompt, training labels | Done |
| 4. Models | Baselines, DeBERTa | Not started |
| 5. Experiments | Section 6 | Not started |
| 6. Trends | Score all reviews, monthly trends | Not started |
| 7. Ship | Dashboard, live box, deployment | Not started |

Phase 1 so far:
- Folders, `.venv` (Python 3.12) and `requirements.txt` are set up.
- `notebooks/01_get_data.ipynb` collects the data. Its test run passed on Kaggle.
- The full Kaggle run is done. Counts before cleaning:

| Product type | Reviews | Products with reviews |
|---|---|---|
| Headphones | 3,123,938 | 56,046 |
| Speakers | 891,534 | 11,890 |
| Tablets | 315,222 | 7,164 |
| Smartwatches | 275,899 | 6,899 |
| Smartphones | 206,030 | 7,607 |

- `data/interim/full` holds `products.parquet` and `reviews_0..9.parquet` (split for download; read as `reviews_*.parquet`).
- `notebooks/02_clean.ipynb` is done: 4,812,623 reviews in, 4,664,907 kept. Removed: no words 13,139, Spanish 58,641, accessory products 17,802, duplicates 58,134. Output is in `data/processed`.
- `notebooks/03_eda.ipynb` is done. It led to the 13 aspects in section 4, `max_length` 256, a product split of 80/10/10 and a plan of 12,000 training reviews.
- `notebooks/04_reference_set.ipynb` has split the products and picked dev (301), test (1,000), train (12,510, at most 30 per product) and validation (1,500) reviews. Claude then labelled dev and test.
- `notebooks/05_llm_labelling.ipynb` tested the prompt on dev and labelled the bulk: 12,510 training and 1,491 validation reviews, in `data/processed/labelled`. Next: the baselines.

`docs/system-design.png` is an older draft (phones only, a different labeller). Where it differs, this file is correct.
