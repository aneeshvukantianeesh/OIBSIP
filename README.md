# OIBSIP - Oasis Infobyte Summer Internship Program

**Track:** Data Science | **Intern:** Sai Aneesh Vukanti
**LinkedIn:** https://www.linkedin.com/in/aneesh-sharma-vukanti-1a636b341

This repository contains my Data Science internship projects for Oasis Infobyte. Each project is a fully commented Jupyter Notebook covering data exploration, visualisation, model training, evaluation and conclusions.

---

## Projects

| # | Project | Type | Best Model | Key Result |
|---|---------|------|-----------|------------|
| 1 | [Iris Flower Classification](./DataScience-Task1-IrisClassification) | Classification | K-Nearest Neighbours | 100% test accuracy, 97.3% 5-fold CV |
| 4 | [Email/SMS Spam Detection](./DataScience-Task4-SpamDetection) | NLP / Classification | Linear SVM | 98.3% accuracy, F1 = 0.93 |
| 5 | [Sales Prediction](./DataScience-Task5-SalesPrediction) | Regression | Polynomial Regression (degree 2) | R2 = 0.987, RMSE = 0.64 |

---

## Project Highlights

**1. Iris Flower Classification**
Classifies flowers into Setosa, Versicolor and Virginica. Compared Logistic Regression, KNN, Decision Tree and Random Forest. Petal length and petal width are the most discriminative features.

**4. Spam Detection**
Text pipeline of cleaning, stop-word removal, stemming and TF-IDF, with Naive Bayes, Logistic Regression and SVM classifiers. Includes a discussion of why recall matters for spam filters, and WordClouds of spam vs ham words.

**5. Sales Prediction**
Predicts sales from TV, Radio and Newspaper ad spend. TV has the biggest impact, followed by Radio. Newspaper has almost no effect. Non-linear models beat the linear baseline because of a TV and Radio interaction.

---

## Tech Stack

Python, Pandas, NumPy, Matplotlib, Seaborn, scikit-learn, NLTK, WordCloud, Jupyter Notebook

---

## How to Run

1. Click the green **Code** button on this repository page and choose **Download ZIP**, then extract it.
2. Open a terminal inside the extracted folder and install the dependencies:

```bash
pip install -r requirements.txt
```

3. Start Jupyter and open any project notebook:

```bash
jupyter notebook
```

Each project folder contains its notebook (.ipynb), an HTML export, its dataset (where needed) and its own README.

---

## Repository Structure

```
OIBSIP/
|-- DataScience-Task1-IrisClassification/
|-- DataScience-Task4-SpamDetection/
|   `-- data/
|-- DataScience-Task5-SalesPrediction/
|   `-- data/
|-- requirements.txt
`-- README.md
```

---

## Contact

**Sai Aneesh Vukanti**
- LinkedIn: https://www.linkedin.com/in/aneesh-sharma-vukanti-1a636b341
- Email: aneeshvukantianesh@gmail.com

#oasisinfobyte #datascience #machinelearning #python
