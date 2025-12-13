# Comparative Study of Industrial Failure Prediction Methods

> Author: Felipe Steigleder Gomes  
> Institution: Escola de Engenharia de Lorena - Universidade de São Paulo
> Year: 2025

---

## 📋 Abstract

This work presents a systematic comparative study between classical statistical methods and Machine Learning algorithms for failure prediction in industrial environments. Four methods are evaluated:

- **Weibull Distribution** (classical statistical method)
- **Random Forest** (tree ensemble)
- **XGBoost** (gradient boosting)
- **Support Vector Machine** (SVM)

The analysis is conducted across three distinct industrial domains using publicly available datasets widely recognized in the predictive maintenance literature.

---

## 🎯 Objectives

### General Objective
Systematically compare the performance of classical statistical methods and Machine Learning algorithms in industrial failure prediction, providing evidence-based guidelines for method selection.

### Specific Objectives
- Evaluate predictive performance across multiple industrial contexts
- Quantify trade-offs between computational complexity and performance
- Analyze statistical significance of observed differences
- Propose practical guidelines for method selection

---

## 📊 Datasets Used

### 1. NASA C-MAPSS (Aerospace)
- **Description:** Simulated turbofan engine degradation data
- **Task:** Regression - RUL (Remaining Useful Life) prediction
- **Source:** [NASA Data Portal](https://data.nasa.gov/dataset/cmapss-jet-engine-simulated-data)
- **Features:** Multi-sensor time series, multiple operating conditions

### 2. AI4I 2020 (General Manufacturing)
- **Description:** Synthetic predictive maintenance data
- **Task:** Binary classification - Failure detection
- **Source:** [UCI ML Repository](https://archive.ics.uci.edu/dataset/601)
- **Features:** Imbalanced data (~3.4% failures), 5 failure types

### 3. Steel Plates Faults (Metallurgical)
- **Description:** Steel plate defect data
- **Task:** Multi-label classification - Detection of 7 defect types
- **Source:** [UCI ML Repository](https://archive.ics.uci.edu/dataset/198)
- **Features:** Multi-label problem, 27 features

---

## 🚀 Installation

### Prerequisites
- Python 3.9 or higher
- pip (Python package manager)

### Step by Step

1. **Clone the repository:**
```bash
git clone https://github.com/your-username/pdm-comparison.git
cd pdm-comparison
```

2. **Create a virtual environment (recommended):**
```bash
python -m venv venv
source venv/bin/activate  # Linux/Mac
# or
venv\Scripts\activate     # Windows
```

3. **Install dependencies:**
```bash
pip install -r requirements.txt
```

4. **Download NASA dataset:**
- Access: https://data.nasa.gov/dataset/cmapss-jet-engine-simulated-data
- Download files: `train_FD001.txt`, `test_FD001.txt`, `RUL_FD001.txt`
- Place in: `data/raw/nasa/`

> **Note:** AI4I and Steel datasets are downloaded automatically via code

---

## 💻 Usage

### Loading Data

```python
from src.data.loader import load_all_datasets

# Load all datasets
datasets = load_all_datasets('FD001')

# Access specific data
nasa_train = datasets['nasa']['train']
ai4i_X = datasets['ai4i']['X']
steel_y = datasets['steel']['y']
```

### Run Exploratory Analysis

```bash
# Open Jupyter Notebook
jupyter notebook

# Navigate to: notebooks/01_EDA_NASA.ipynb
```

### Run Complete Experiments

```bash
python src/experiments/run_experiments.py
```

Results will be saved in:
- `results/tables/` - Consolidated tables
- `results/figures/` - Generated plots

---

## 📁 Project Structure

```
PDM_PROJECT/
├── README.md                      # This file
├── requirements.txt               # Dependencies
├── .gitignore                    # Git ignored files
│
├── data/
│   ├── raw/nasa/                 # NASA data (manual)
│   └── processed/                # Processed data cache
│
├── notebooks/
│   ├── 01_EDA_NASA.ipynb        # NASA exploratory analysis
│   ├── 02_EDA_AI4I.ipynb        # AI4I exploratory analysis
│   ├── 03_EDA_Steel.ipynb       # Steel exploratory analysis
│   └── 04_Results_Analysis.ipynb # Results analysis
│
├── src/
│   ├── data/
│   │   ├── loader.py            # Dataset loading
│   │   └── preprocessing.py     # Preprocessing
│   │
│   ├── models/
│   │   ├── weibull.py          # Weibull Distribution
│   │   ├── random_forest.py    # Random Forest
│   │   ├── xgboost_model.py    # XGBoost
│   │   └── svm_model.py        # SVM
│   │
│   ├── evaluation/
│   │   ├── metrics.py          # Evaluation metrics
│   │   └── statistical_tests.py # Statistical tests
│   │
│   ├── experiments/
│   │   ├── pipeline.py         # Experimental pipeline
│   │   └── run_experiments.py  # Main script
│   │
│   └── visualization/
│       └── plots.py            # Plot generation
│
└── results/
    ├── figures/                 # Plots
    └── tables/                  # Results tables
```

---

## 📈 Results

### Comparative Table (Preview)

| Method | NASA (RMSE) | AI4I (F1) | Steel (F1) | Time (s) | Rank |
|--------|-------------|-----------|------------|----------|------|
| Weibull | TBD | TBD | TBD | TBD | - |
| R.Forest | TBD | TBD | TBD | TBD | - |
| XGBoost | TBD | TBD | TBD | TBD | - |
| SVM | TBD | TBD | TBD | TBD | - |

> **Note:** Complete results will be updated after experiments completion

### Main Findings

🔍 _Under development - Results will be published soon_

---

## 📚 Methodology

### Experimental Pipeline

1. **Preprocessing:**
   - Feature normalization
   - Imbalance handling (AI4I)
   - Temporal feature engineering (NASA)

2. **Training:**
   - Stratified cross-validation
   - Hyperparameter optimization
   - Overfitting control

3. **Evaluation:**
   - Problem-specific metrics
   - Statistical significance tests
   - Computational complexity analysis

### Metrics Used

**Regression (NASA):**
- RMSE (Root Mean Squared Error)
- MAE (Mean Absolute Error)
- R² (Coefficient of Determination)
- NASA Scoring Function

**Classification (AI4I, Steel):**
- Accuracy, Precision, Recall, F1-Score
- AUC-ROC
- Confusion Matrix

---

## 🤝 Contributing

This is an academic project, but suggestions are welcome:

1. Fork the project
2. Create a branch (`git checkout -b feature/suggestion`)
3. Commit your changes (`git commit -m 'Add suggestion'`)
4. Push to branch (`git push origin feature/suggestion`)
5. Open a Pull Request

---

## 📄 Citation

If you use this work in your research, please cite:

```bibtex
@mastersthesis{yourname2024,
  author  = {Your Name},
  title   = {Comparative Study of Industrial Failure Prediction Methods},
  school  = {Institution Name},
  year    = {2024},
  type    = {Bachelor's Thesis},
  url     = {https://github.com/your-username/pdm-comparison}
}
```

---

## 📝 License

This project is under the MIT license. See [LICENSE](LICENSE) file for details.

---

## 👤 Author

**[Your Name]**
- 📧 Email: your.email@example.com
- 🔗 LinkedIn: [your-profile](https://linkedin.com/in/your-profile)
- 🐙 GitHub: [@your-username](https://github.com/your-username)

---

## 🙏 Acknowledgments

- Prof. [Advisor Name] for guidance
- [Institution Name] for infrastructure
- Open-source community for libraries used
- NASA, UCI ML Repository for dataset availability

---

## 📅 Project Status

- [x] Initial structure
- [x] Data loading
- [ ] Exploratory analysis
- [ ] Model implementation
- [ ] Experiments
- [ ] Results analysis
- [ ] Final documentation

**Last update:** December 2024