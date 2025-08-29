# Fake News Detection with BERT — MSc AI Assignment

Hi, I’m **Karan Kapadia**. This repository contains my assignment on detecting fake news with a **BERT**-based classifier.

---

## 📦 Files & Data Locations

- **Notebook (in repo):** `DetectingFakeNews_BERT.ipynb`
- **Datasets on Google Drive:** `True.csv`, `Fake.csv`
- **Drive folder:** https://drive.google.com/drive/folders/1Sz882bCFaGKLiYpRhtrK1E3r7ySiJe8Z?usp=sharing

> Only the notebook lives in the repository. The datasets are hosted on Google Drive to keep the repo lightweight.

---

## 🧠 Approach (at a glance)

1. Load `True.csv` and `Fake.csv`, label them (`True` = 1, `Fake` = 0), and merge.  
2. Train/val/test split with consistent `random_state=1337`.  
3. Tokenize text with Hugging Face **`transformers`** (BERT tokenizer).  
4. Fine-tune a pre-trained **BERT** model for binary classification.  
5. Evaluate with **accuracy, precision, recall, F1** and plot training curves.

---

## 🚀 Quickstart

### 1) Environment
```bash
python3 -m venv .venv
source .venv/bin/activate   # macOS/Linux
.venv\Scripts\Activate.ps1  # Windows PowerShell
pip install -r requirements.txt
```

### 2) Get the data
- **Manual:** download `True.csv` and `Fake.csv` from the Drive link and place them next to the notebook.  
- **CLI (optional):** using `gdown`:
```bash
pip install gdown
gdown --folder "https://drive.google.com/drive/folders/1Sz882bCFaGKLiYpRhtrK1E3r7ySiJe8Z?usp=sharing" -O .
# Ensure the files exist as: ./True.csv and ./Fake.csv
```

### 3) Run the notebook
```bash
jupyter notebook
```
Open `DetectingFakeNews_BERT.ipynb` and run all cells.

---

## 🧰 Requirements

See `requirements.txt` for full install list. Core libraries:
- `pandas`, `numpy` — data handling
- `scikit-learn` — metrics & splits
- `torch` — backend
- `transformers` — BERT + tokenizer
- `matplotlib`, `seaborn` — plots
- `jupyter` — notebook
- `gdown` (optional) — download from Drive

---

## 📂 Expected Layout
```
.
├── DetectingFakeNews_BERT.ipynb
├── True.csv           # from Drive
├── Fake.csv           # from Drive
├── requirements.txt
└── README.md
```

---

## 📝 Notes
- Training BERT is fastest on a **GPU**; CPU will work but is slower.
- For reproducibility, I use `random_state=1337` where applicable.
- Replace the “Results” section in the notebook with your final metrics (e.g., F1/accuracy).

---

✍️ Made with ❤️ by **Karan Kapadia**
