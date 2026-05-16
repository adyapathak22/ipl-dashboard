# 🏏 IPL Predict — Winner Prediction Dashboard

A Flask-based ML dashboard for predicting IPL match winners using Logistic Regression & Random Forest.

## Features
- **Win Probability Predictor** — Select teams, venue, toss details → get predictions from 2 models + ensemble
- **IPL Statistics Dashboard** — Season-wise charts, team performance, venue analysis, head-to-head comparison
- **Player Stats** — Top batsmen, bowlers, and strike rate leaderboards

## Setup

### 1. Install dependencies
```bash
pip install -r requirements.txt
```

### 2. Add your Kaggle IPL dataset
Place your CSV files in the `data/` folder. The app looks for:
- `data/matches.csv` — Match results (required)
- `data/deliveries.csv` — Ball-by-ball data (optional, for player stats)

**Expected columns in matches.csv:**
`season, team1, team2, venue, toss_winner, toss_decision, winner, result, result_margin, player_of_match`

> If no dataset is found, synthetic data is auto-generated so you can still explore the UI.

### 3. Run
```bash
python app.py
```

Visit: **http://localhost:5000**

## Kaggle Datasets
- [IPL Complete Dataset](https://www.kaggle.com/datasets/patrickb1912/ipl-complete-dataset-20082020)
- [IPL 2008–2022](https://www.kaggle.com/datasets/vora1011/ipl-2008-to-2021-all-match-dataset)

## Models
| Model | Description |
|-------|-------------|
| Logistic Regression | Fast, interpretable baseline |
| Random Forest | Ensemble of decision trees, more robust |
| Ensemble | Average of both models |

## Project Structure
```
ipl_dashboard/
├── app.py                 # Flask routes
├── requirements.txt
├── data/                  # Put your CSVs here
│   └── matches.csv
├── models/
│   ├── predictor.py       # ML training & prediction
│   └── stats.py           # Historical statistics
├── templates/
│   └── index.html         # Dashboard HTML
└── static/
    ├── css/style.css
    └── js/main.js
```
