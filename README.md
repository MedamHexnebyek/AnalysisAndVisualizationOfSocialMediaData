# Analysis and Visualization of Social Media Data

Internship research and analysis project focused on exploring, analyzing, and visualizing social media discussion structures, user interactions, comment hierarchies, and sentiment/importance signals across **1M+ Reddit `r/programming` comments** (2006–2022).

---

## 📁 Repository Structure

```text
AnalysisAndVisualizationOfSocialMediaData/
├── data/
│   ├── raw/                                # Raw Parquet datasets (ignored in Git; downloaded via loader)
│   └── processed/                          # Converted CSV datasets (ignored in Git; created via parquet_to_csv)
├── docs/
│   └── Summer Internship- Analysis and Visualization of Social Media Data (1).pptx
│                                           # Internship project presentation slides
├── outputs/
│   ├── figures/                            # Generated 300 DPI plots, dashboards, and interactive HTML tree
│   └── sentiment_importance/               # Enriched CSV (reddit_sentiment_importance.csv; ignored in Git)
├── scripts/
│   ├── __init__.py                         # Package marker
│   ├── loader.py                           # Script to download raw Parquet dataset from Hugging Face
│   └── parquet_to_csv.py                   # Script to convert raw Parquet data to CSV format via DuckDB
├── main.ipynb                              # Primary DuckDB, comment-tree DAG, EDA & VADER/importance pipeline
├── sentiment_importance_eda_showcase.ipynb # Deep-dive sentiment/importance EDA & TF-IDF ML baseline notebook
├── requirements.txt                        # Python project dependencies
├── .gitignore                              # Git ignore configuration
└── README.md                               # Project documentation
```

---

## 🚀 Getting Started (For Team Members)

### 1. Clone the Repository
```bash
git clone https://github.com/sah-rohit/AnalysisAndVisualizationOfSocialMediaData.git
cd AnalysisAndVisualizationOfSocialMediaData
```

### 2. Set Up a Virtual Environment
It is recommended to use a dedicated Python virtual environment (Python 3.10+):

**Windows (PowerShell):**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install --upgrade pip
pip install -r requirements.txt
```

> **Note for Graphviz:** If you are rendering network trees with Graphviz, ensure the Graphviz system binary is installed on your OS ([download page](https://graphviz.org/download/)) and added to your system `PATH`.

---

## 📥 Fetching & Preparing the Dataset

The primary dataset (`~240 MB` raw Parquet) is hosted on Hugging Face (`HuggingFaceGECLM/REDDIT_comments`) and is excluded from Git to keep the repository lightweight.

1. **Download the raw Parquet file into `data/raw/`:**
   ```bash
   python scripts/loader.py
   ```
   This downloads:
   - `data/raw/data/programming-00000-of-00007-682384b233d9a62b.parquet`

2. **Convert the Parquet file into CSV for `main.ipynb`:**
   ```bash
   python scripts/parquet_to_csv.py
   ```
   This writes:
   - `data/processed/data/programming-00000-of-00007-682384b233d9a62b.csv`

---

## 📊 Running the Analysis

Launch JupyterLab or Jupyter Notebook from the repository root:

```bash
jupyter lab
# or
jupyter notebook
```

### 1. Core Pipeline & Hierarchy Analysis — `main.ipynb`
Run `main.ipynb` first to process the full dataset (**1,071,907 raw comments** across **43,354 threads**):
1. Load and query the processed CSV using **DuckDB** (`reddit_comments` view) and run data quality / duplicate audits.
2. Reconstruct recursive discussion trees (`WITH RECURSIVE`) and export static/interactive **Graphviz** diagrams (`comment_tree.png`, `comment_tree_interactive.html`).
3. Generate core EDA visualizations in `outputs/figures/` (`comment_hierarchy.png`, `activity_analysis.png`, `engagement_and_authors.png`, `common_words.png`, `most_active_discussions.png`, `thread_depth_and_branching.png`, `project_dashboard.png`).
4. Filter empty/deleted/removed comments (**1,002,084 cleaned rows**), compute **VADER sentiment**, **NLTK Treebank word counts**, and weighted **importance tiers** (`Low`, `Medium`, `High`), exporting:
   - `outputs/sentiment_importance/reddit_sentiment_importance.csv`
   - `outputs/figures/sentiment_distribution_bar_chart.png`
   - `outputs/figures/importance_distribution_bar_chart.png`

### 2. Sentiment, Importance & ML Showcase — `sentiment_importance_eda_showcase.ipynb`
Run `sentiment_importance_eda_showcase.ipynb` (reads `outputs/sentiment_importance/reddit_sentiment_importance.csv` locally or auto-discovers it on Kaggle) to explore:
1. KPIs, sentiment × importance cross-tabulation, and VADER compound score distributions.
2. 16.5-year longitudinal polarity and high-importance rate trends (2006–2022).
3. Behavioral signals (score, length, controversiality), `t3_` vs. `t1_` hierarchy splits, and critical engineering keyword profiling (`security`, `vulnerability`, `crash`, `failure`, `outage`, etc.).
4. Numeric correlation matrix and a **TF-IDF + Logistic Regression** sentiment baseline.
5. Saves all 7 showcase figures at 300 DPI to `outputs/figures/`:
   - `sentiment_importance_overview.png`
   - `vader_compound_score_anatomy.png`
   - `longitudinal_sentiment_evolution.png`
   - `behavioral_signals_sentiment_importance.png`
   - `hierarchy_sentiment_composition.png`
   - `critical_keywords_sentiment.png`
   - `correlation_and_ml_baseline.png`

---

## 📑 Presentation & Documentation

- Project overview slides are stored in [`docs/Summer Internship- Analysis and Visualization of Social Media Data (1).pptx`](docs/Summer%20Internship-%20Analysis%20and%20Visualization%20of%20Social%20Media%20Data%20(1).pptx).

---

## 🤝 Collaboration Guidelines

1. **Keep large files out of Git**: Never commit `.parquet`, `.csv`, `.rar`, or `.cache/` files to Git (`.gitignore` already excludes `data/raw/*`, `data/processed/*`, and `*.csv`).
2. **Feature branches**: Create feature branches (`git checkout -b feature/your-feature`) for new analysis tasks or scripts.
3. **Clean notebooks**: Clear large notebook outputs before committing if the diff is too noisy, or push clean checkpoints.
