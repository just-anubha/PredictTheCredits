# 🎬 PredictTheCredits

> *Because someone had to tell Hollywood when to stop.*

A machine learning web app that predicts whether a movie will be a **BLOCKBUSTER, HIT, AVERAGE, or FLOP** — trained on real scraped box office data, enriched via TMDB, and deployed as an interactive Streamlit app.

🔗 **Live Demo:** [predict-the-credits.streamlit.app](https://predict-the-credits.streamlit.app)

---

## ✨ what it does

You enter a movie's details — genre, budget, runtime, popularity, release month — and the model tells you if it's going to make it or break it. With a confidence score. And studio insights. Like a mini A24 in your browser.

---

## 🧠 how it works

```
Raw box office data (scraped)
        ↓
Cleaned + enriched via TMDB API
        ↓
Random Forest Classifier trained on 96 movies, 7 features
        ↓
Streamlit UI with sliders, dropdowns, confidence score
        ↓
BLOCKBUSTER / HIT / AVERAGE / FLOP
```

---

## 🎯 features

- 🎬 Predicts across **Bollywood + Hollywood**
- 🎭 Supports 7 genres — Action, Drama, Horror, Romance, Thriller, Adventure, Animation
- 📊 Confidence score with visual progress bar
- 🎥 Studio Insights engine — flags high budget risk, low popularity, long runtime
- 🎉 Balloons on BLOCKBUSTER prediction (obviously)

---

## 🛠️ stack

| layer | tech |
|---|---|
| ML Model | scikit-learn (Random Forest) |
| Data | Wikipedia scraping + TMDB API |
| Frontend | Streamlit |
| Data Processing | pandas, numpy |
| Deployment | Streamlit Community Cloud |

---

## 📁 project structure

```
PredictTheCredits/
├── app.py          # Streamlit UI + prediction logic
├── train.py        # model training pipeline
├── dataset.py      # data scraping + TMDB enrichment
├── predict.py      # prediction helper functions
├── features.py     # feature engineering
├── model.pkl       # trained Random Forest model
├── model_meta.pkl  # label encoders + metadata
├── movies_ml.csv   # cleaned training dataset
└── requirements.txt
```

---

## 🚀 run locally

```bash
git clone https://github.com/just-anubha/PredictTheCredits.git
cd PredictTheCredits
pip install -r requirements.txt
python -m streamlit run app.py
```

---

## 📊 model details

- **Algorithm:** Random Forest Classifier
- **Training data:** 96 movies (Bollywood + Hollywood)
- **Features:** Industry, Genre, Box office gross, Budget, Runtime, Popularity score, Release month
- **Output classes:** Blockbuster · Hit · Average · Flop

---

*Built as Day 6 of the [WhenDataTalks](https://github.com/just-anubha/WhenDataTalks) series — where data gets to talk and movies get judged.* 🍿
