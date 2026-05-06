# 📊 Smart Customer Analytics Assistant

A business intelligence tool for retail store managers — built with BERT, Random Forest, and Streamlit.

---

## What This Project Does

This is **not** a tool for customers. It is a tool **about** customers — used by store managers and business analysts to understand customer behaviour, predict demand, and monitor sentiment.

| Page | What it does |
|---|---|
| 🎙️ Ask the Assistant | Speak or type — chatbot answers product and policy queries |
| 😊 Sentiment Monitor | BERT analyses all customer reviews, shows positive/negative split with alert if negativity is high |
| 📈 Sales Dashboard | Interactive charts with AI-written insight captions below each one |
| 🔮 Sales Prediction | Random Forest predicts demand score per product category |
| 👥 Customer Intel | GOLD/SILVER/BRONZE tier breakdown + live customer value predictor |
| 📂 Upload Data | Manager uploads their own CSV/Excel — everything updates automatically |

---

## Project Structure

```
smart-analytics-complete/
├── app.py                  ← main Streamlit app (all 6 pages)
├── requirements.txt        ← all dependencies
├── run_windows.bat         ← one-click Windows launcher
│
├── modules/
│   ├── chatbot.py          ← FAQ + product chatbot (original, unchanged)
│   ├── sentiment.py        ← BERT sentiment analysis (original, unchanged)
│   └── prediction.py       ← Random Forest models (original, unchanged)
│
├── data/
│   ├── chatbot.json        ← FAQ question-answer pairs
│   ├── products.csv        ← product catalog
│   ├── customers.xlsx      ← customer records
│   ├── sales.csv           ← historical sales
│   ├── reviews.csv         ← raw reviews
│   └── reviews_labeled.csv ← BERT-labeled reviews
│
└── models/
    └── sales_model.pkl     ← saved Random Forest model
```

---

## How to Run — Step by Step (Windows + VS Code)

### Step 1 — Install Python
Download Python **3.9, 3.10, 3.11, or 3.12** from:
👉 https://www.python.org/downloads/

> ⚠️ Do NOT use Python 3.13 or 3.14 — they have known bugs with venv on Windows.
> During install: **tick "Add Python to PATH"**

Verify installation — open PowerShell and run:
```
python --version
```
You should see `Python 3.9.x` or similar.

---

### Step 2 — Open in VS Code
```
File → Open Folder → select the smart-analytics-complete folder
```

---

### Step 3 — Open Terminal in VS Code
```
Terminal → New Terminal    (or press Ctrl + `)
```

---

### Step 4 — Create Virtual Environment
Use a supported Python version explicitly so Windows does not accidentally pick Python 3.13 or 3.14.

Recommended:
```powershell
py -3.10 -m venv venv
```

You can also use Python 3.11 or 3.12:
```powershell
py -3.11 -m venv venv
```

```powershell
py -3.12 -m venv venv
```

If this fails with a KeyboardInterrupt error, your Python version has a venv bug.
Use this instead:
```powershell
py -3.10 -m venv venv --without-pip
```

---

### Step 5 — Activate Virtual Environment
```powershell
.\venv\Scripts\Activate.ps1
```

If you get a permissions error, run this once first:
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```
Then activate again.

You will see `(venv)` at the start of your terminal — that means it is active.

---

### Step 6 — Install pip (only if Step 4 used --without-pip)
```bash
python -m ensurepip --upgrade
pip install --upgrade pip
```

---

### Step 7 — Install All Dependencies
```bash
python -m pip install -r requirements.txt
```
If you already created `venv` and hit a missing-package error, rebuild it cleanly so `pip` does not keep a partial install:
```powershell
deactivate
Remove-Item -Recurse -Force venv
py -3.10 -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```
This installs everything including PyTorch and BERT.
**First run takes 3–5 minutes** — it downloads about 500MB of libraries.

---

### Step 8 — Run the App
After activation, run:
```bash
python -m streamlit run app.py
```

Or on Windows without activating first:
```powershell
.\venv\Scripts\python.exe -m streamlit run app.py
```

The app opens automatically at:
```
http://localhost:8501
```

Open this in **Chrome or Edge** for best experience (voice input requires Chrome/Edge).

---

## How to Use Each Page

### 🎙️ Ask the Assistant
- Click **"🎙 Click to speak"** and speak your query (Chrome/Edge only)
- OR type in the chat box at the bottom
- Ask about products, prices, discounts, policies, payment methods

### 😊 Sentiment Monitor
- Shows positive/negative split of all customer reviews
- Red alert appears if negativity is above 40%
- Test any review live using the text box at the bottom

### 📈 Sales Dashboard
- View transactions, discounts, payment methods by category
- Each chart has an **AI Insight** box below explaining what the data means
- Use the Category Deep Dive to zoom into any specific category

### 🔮 Sales Prediction
- Click **Train / Retrain Model** to train Random Forest on your sales data
- Bar chart shows demand score per category
- Higher score = higher predicted demand = stock more of this category

### 👥 Customer Intel
- See GOLD / SILVER / BRONZE tier breakdown by city and occupation
- Scroll down to **Predict a Customer's Tier** — fill in the form and click Predict Now

### 📂 Upload Data
- Upload your own products CSV, customers Excel, or sales CSV
- All pages update automatically with the new data
- Click **Retrain All Models Now** after uploading customer data

---

## How It Works — Technical Explanation

```
Manager opens app
       │
       ├─ Asks question → chatbot.py → fuzzy match on FAQ + product data → reply
       │
       ├─ Views sentiment → sentiment.py → DistilBERT → POSITIVE/NEGATIVE per review
       │
       ├─ Views sales → products.csv → Plotly charts → AI insight generated from data stats
       │
       ├─ Views predictions → prediction.py → Random Forest Regressor → demand % per category
       │
       ├─ Views customers → prediction.py → Random Forest Classifier → GOLD/SILVER/BRONZE
       │
       └─ Uploads data → new file saved → session_state path updated → all pages refresh
```

### Models Used
| Model | Task | Library |
|---|---|---|
| DistilBERT | Sentiment classification on reviews | HuggingFace Transformers |
| Random Forest Classifier | Customer tier prediction | scikit-learn |
| Random Forest Regressor | Sales demand forecasting | scikit-learn |
| Fuzzy Matching | Chatbot FAQ matching | fuzzywuzzy |

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `python -m venv venv` crashes | Recreate the environment with a supported version such as `py -3.10 -m venv venv` or `py -3.10 -m venv venv --without-pip` |
| Activation permission error | Run `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser` |
| `ModuleNotFoundError` | First confirm the app is running from the project venv: `python -c "import sys; print(sys.executable)"`. Then run `python -m pip install -r requirements.txt`. If the missing package is `exceptiongroup` on Python 3.10, the environment is incomplete: run `python -m pip install exceptiongroup` or recreate `venv` and reinstall from `requirements.txt`. If the path points to Python 3.13 or 3.14 outside `venv`, activate the venv again or start the app with `python -m streamlit run app.py` (or `.\venv\Scripts\python.exe -m streamlit run app.py`). If the env itself was created with Python 3.13 or 3.14, delete `venv` and recreate it with Python 3.10, 3.11, or 3.12. |
| BERT loads slowly | Normal on first run — downloads ~250MB model, fast after that |
| Voice input not working | Switch to Chrome or Edge — Firefox does not support Web Speech API |
| `openpyxl` error on customers page | Run `pip install openpyxl` |
| Upload fails with column error | Check your CSV has the same column names as the original files |

---

## Industry Context

This project falls in the category of **Conversational Business Intelligence (BI)** — one of the fastest-growing areas in enterprise software. Major tools like Power BI, Tableau, and ThoughtSpot are all moving toward natural language querying. This project demonstrates those same concepts at a domain-specific level for retail analytics.

**One-line project description for your viva:**
> *"A conversational business intelligence system that enables retail store managers to query customer analytics data using voice and natural language, powered by BERT sentiment analysis and Random Forest prediction models, with support for dynamic dataset upload."*
