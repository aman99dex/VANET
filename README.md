# 🚗 IoV Intrusion Detection System

> **Signature-Based IDS for Internet-of-Vehicles using the VeReMi Dataset**

A machine-learning pipeline that detects misbehaving vehicles in Vehicular Ad-hoc Networks (VANETs).  
The system compares two data-preprocessing strategies — **with SMOTE** and **without SMOTE** — across six different classifiers, providing a thorough performance analysis.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| **K-Means Cluster Sampling** | Maintains data diversity while controlling dataset size |
| **Dual Pipeline** | Compares SMOTE-based oversampling vs class-weight balancing |
| **Z-Score Normalization** | Standardises features for consistent model training |
| **Information Gain Feature Selection** | Selects discriminative features via mutual-information scores |
| **6 ML Models** | Decision Tree, Random Forest, Extra Trees, XGBoost, Hard Voting Ensemble, Stacking Ensemble |
| **Comprehensive Evaluation** | Accuracy, Precision, Recall, F1-Score & confusion matrices for every model |

---

## 🏗️ Pipeline Architecture

```mermaid
flowchart TD
    A["VeReMi Dataset (CSV)"] --> B["Load & Sample"]
    B --> C["Prepare Features & Labels"]
    C --> D["Label Encoding"]
    D --> E["Train / Test Split (70/30)"]
    E --> F["K-Means Cluster Sampling"]

    F --> G["Pipeline A – No SMOTE"]
    F --> H["Pipeline B – With SMOTE"]

    G --> I["Z-Score Normalization"]
    H --> J["Z-Score Normalization"]

    I --> K["Information Gain Feature Selection"]
    J --> L["Information Gain Feature Selection"]

    K --> M["Train & Evaluate Models"]
    L --> N["Train & Evaluate Models"]

    M --> O["Comparative Analysis & Visualisation"]
    N --> O
```

---

## 🤖 Models

| # | Model | Key Hyperparameters |
|---|---|---|
| 1 | **Decision Tree** | `max_depth=None`, `criterion='entropy'`, `class_weight='balanced'` |
| 2 | **Random Forest** | `n_estimators=800`, `max_features=None`, `class_weight='balanced'` |
| 3 | **Extra Trees** | `n_estimators=800`, `criterion='entropy'`, `class_weight='balanced'` |
| 4 | **XGBoost** | `n_estimators=1000`, `max_depth=15`, `learning_rate=0.005` |
| 5 | **Hard Voting** | Majority-rule ensemble of the above four base models |
| 6 | **Stacking Ensemble** | Base = 4 models above, Meta = XGBoost (`n_estimators=200`, `max_depth=5`), `cv=5` |

---

## 📊 Dataset — VeReMi

The **VeReMi (Vehicular Reference Misbehavior)** dataset is a well-known benchmark for evaluating misbehavior detection in VANETs.

| Property | Value |
|---|---|
| Expected file | `Veremi_final_dataset.csv` |
| Sample size used | 200 000 rows |
| Features | 19 numeric features (position, speed, acceleration, heading + noise variants) |
| Target column | `type` (binary: class 2 = normal, class 3 = attacker) |

> [!NOTE]
> The dataset CSV is **not** included in this repository due to its size.  
> You can obtain the VeReMi dataset from [its official sources](https://veremi-dataset.github.io/) and place the file as `Veremi_final_dataset.csv` in the project root before running the notebook.

---

## ⚙️ Installation

```bash
# 1. Clone the repository
git clone <repo-url>
cd vedimt

# 2. Create & activate a virtual environment
python -m venv .venv
source .venv/bin/activate   # Linux / macOS
# .venv\Scripts\activate    # Windows

# 3. Install dependencies
pip install -r requirements.txt
```

---

## 🚀 Usage

1. Place the `Veremi_final_dataset.csv` file in the project root directory.
2. Open the notebook:

```bash
jupyter notebook iov_ids_complete_v4_fixed.ipynb
```

3. Run all cells sequentially.  
   The notebook will:
   - Load and preprocess the dataset
   - Split data into train/test sets
   - Run both pipelines (SMOTE / No-SMOTE)
   - Train all six models
   - Output comparative metrics and confusion matrices into `results/`

---

## 📂 Project Structure

```
vedimt/
├── .gitignore                          # Git ignore rules
├── requirements.txt                    # Python dependencies
├── iov_ids_complete_v4_fixed.ipynb     # Main IDS notebook (v5)
├── README.md                           # This file
└── results/                            # Output visualisations
    ├── all_models_confusion_matrices.png
    ├── best_model_confusion_matrices.png
    ├── confusion_matrices_all_models.png
    ├── model_comparison.png
    └── smote_comparison.png
```

---

## 📈 Sample Results

Results from a previous run on 200 000 samples:

| Model | No SMOTE Accuracy | With SMOTE Accuracy | No SMOTE F1 | With SMOTE F1 |
|---|---|---|---|---|
| Decision Tree | 0.6724 | 0.7469 | 0.7192 | 0.7657 |
| Extra Trees | 0.8477 | 0.8443 | 0.8139 | 0.8120 |
| Random Forest | 0.8530 | 0.8391 | 0.8110 | 0.8091 |
| Stacking Ensemble | **0.8622** | **0.8541** | 0.7986 | 0.7992 |
| XGBoost | 0.7732 | 0.8573 | 0.7917 | 0.8102 |

> Best overall accuracy was achieved by the **Stacking Ensemble (No SMOTE)** at **86.22 %**.

---

## 📝 Version History

### v5 (current)
- Increased sampling ratio to **100 %** for maximum data retention
- **Removed PCA** — avoids losing discriminative feature information
- Optimised hyperparameters for all models (deeper trees, more estimators)
- IG threshold-based feature selection instead of fixed count
- **No accuracy smoothing** — all gains come from better data usage and tuning
- Added **Hard Voting Classifier** alongside Stacking Ensemble
- **Dual pipeline** comparison (SMOTE vs No-SMOTE)

---

## 📄 License

This project is provided for **educational and research purposes**.  
Please specify your preferred open-source licence (e.g. MIT, Apache-2.0) if you intend to distribute it.

---

## 🙏 Acknowledgements

- [VeReMi Dataset](https://veremi-dataset.github.io/) — Vehicular Reference Misbehavior dataset
- [scikit-learn](https://scikit-learn.org/) — Machine-learning library
- [imbalanced-learn](https://imbalanced-learn.org/) — SMOTE implementation
- [XGBoost](https://xgboost.readthedocs.io/) — Gradient boosting library
