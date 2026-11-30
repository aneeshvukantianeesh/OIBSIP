# Task 4 · Email / SMS Spam Detection
**OIBSIP – Data Science Track**

NLP binary classifier (spam vs ham) on the **SMS Spam Collection** dataset (5,572 messages, 13.4 % spam), stored in `data/sms.tsv`.

## Pipeline
lowercase → URL/punctuation/digit removal → stop-word removal (NLTK) → Porter stemming → **TF-IDF** (uni+bigrams) → classifiers.

## Results (20 % stratified hold-out)
| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| Multinomial Naive Bayes | 0.9785 | 0.9845 | 0.8523 | 0.9137 |
| Logistic Regression | 0.9767 | 0.9073 | 0.9195 | 0.9133 |
| **Linear SVM** | **0.9830** | 0.9577 | 0.9128 | **0.9347** |

Also includes: TF-IDF explanation, why recall matters for spam filtering, confusion matrices, WordCloud bonus (spam vs ham), and a live prediction demo.

## Run it
```bash
pip install -r ../requirements.txt
python -c "import nltk; nltk.download('stopwords')"   # optional; falls back to sklearn stop-words
jupyter notebook Spam_Detection.ipynb
```
