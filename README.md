# Data-Driven Knowledge Discovery in Humanitarian Operations Using Topic Modeling

This repository archives the code, configuration settings, experiment outputs, expert validation responses, and thematic mapping supporting the manuscript *"Data-Driven Knowledge Discovery in Humanitarian Operations Using Topic Modeling"* (submitted to *Operations Research Forum*).

## Repository Structure

| Path | Description |
| :--- | :--- |
| `topic_modeling_code/Topic Modeling - Humanitarian Operations.ipynb` | Main Jupyter notebook with data cleaning, preprocessing, 50-run LDA/LSA grid search, final LDA model training, proportional Mann–Kendall trend analysis, pandemic classification, and archived computational outputs. |
| `dataset/corpus_manifest_28469.csv` | Bibliographic manifest of the 28,469 included peer-reviewed articles (DOI, database source, publication year; 22,573 Web of Science + 5,896 Scopus, 1993–2023). |
| `results/experiment_results_50_runs.csv` | Complete 50-configuration hyperparameter grid search (40 LDA + 10 LSA) reporting raw (`C_raw`, `P_raw`, `D_raw`) and normalized (`C_norm`, `P_norm_inverted`, `D_norm`, `M_S = (C + D) / 2`) metrics. |
| `results/topic_mapping_15_to_10.csv` | Mapping from the 15 initial LDA topics to the 10 expert-consolidated themes, together with publication totals (1993–2023) and proportional Mann–Kendall trend results (Kendall's τ, raw *p*-values, and Benjamini–Hochberg adjusted *p*-values). |
| `survey/expert_validation_anonymized_n8.csv` | Anonymized validation survey instrument and responses from the 8 domain experts (6 external academics and 2 co-authors), covering topic-level keyword coherence, title appropriateness, open-ended comments, overall model grade, and thematic coverage. |

## Search & Preprocessing Settings

- **Databases & Fields:** Scopus (`TITLE-ABS-KEY`) and Web of Science Core Collection (`TS=`), extracted in June 2024.
- **Query:** `(disaster OR relief OR humanita*) AND (logistic* OR (supply AND chain) OR operati* OR respons* OR prepare* OR mitigat* OR recover*)`
- **Filters:** Peer-reviewed journal articles (`Article`), English, 1993–2023.
- **PRISMA Filtering:** 37,547 raw records (30,024 WoS + 7,523 Scopus) → 7,484 incomplete records removed + 1,594 duplicates removed → **28,469** final articles.
- **Preprocessing (`NLTK` + `Gensim`):** Lowercasing, alphabetic token extraction (`[a-zA-Z]+`), minimum token length ≥ 4 (`len(w) > 3`), standard 198-term NLTK English stop-word list (no custom domain stop words), `WordNetLemmatizer`, and Gensim dictionary filtering (`no_below=5`, `no_above=0.5`).
- **Selected Model:** LDA (`k = 15`, `alpha = 'symmetric'`, `eta = 'symmetric'`, `random_state = 42`, `passes = 10`, `iterations = 100`), achieving the top composite score `M_S = 0.8913` (`C_raw = 0.5112`, `D_raw = 0.8067`, `P_raw = 393.67`).
- **Pandemic Classification (Figure 6):** Case-insensitive regular expression `r'(?i)\b(pandemi\w*|covid|coronavirus)\b'` applied to concatenated titles, abstracts, and author keywords.

## Reproducibility Note

Because Gensim's LDA estimation is stochastic and sensitive to underlying numerical library (`numpy`, `gensim`) and tokenization (`nltk`) versions across environments, exact topic index permutations may vary if re-trained on newer software stacks. All figures, tables, and trend statistics reported in the manuscript are directly traceable to the archived computational outputs preserved in `Topic Modeling - Humanitarian Operations.ipynb` and the CSV tables in `results/`.

## License

This repository is distributed under the license included in `LICENSE`.
