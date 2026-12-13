# Customer Churn Analysis

Exploratory analysis, churn prediction and customer segmentation on telecom customer data, in Python.

## What it does

- Loads and cleans the raw churn dataset
- Exploratory data analysis: churn rate by contract type, tenure, services and charges
- Feature engineering and scaling (`StandardScaler`, encoding of categorical columns)
- Trains classification models to predict churn and compares them on standard metrics
- Applies clustering to segment customers by behaviour, so retention effort can be targeted

## Files

```
├── DStools_v4 (2) (1) (1).ipynb   # main analysis notebook
├── churn.csv                      # dataset
└── README.md
```

## Run it

```bash
git clone https://github.com/Fares7-coder/Customer-Churn-Analysis.git
cd Customer-Churn-Analysis
pip install pandas numpy matplotlib scikit-learn jupyter
jupyter notebook "DStools_v4 (2) (1) (1).ipynb"
```

Run the cells in order.

## Tech

Python · Jupyter · pandas · NumPy · scikit-learn · Matplotlib

## What I'd improve next

- [ ] Rename the notebook to `churn_analysis.ipynb` — the `(2) (1) (1)` suffixes are download artefacts
- [ ] Add the `requirements.txt` this README used to reference
- [ ] Split the notebook into `01_eda.ipynb` and `02_modeling.ipynb`
- [ ] Move `churn.csv` out of the repo and link to its source
- [ ] Report the best model's accuracy, precision and recall here

---

**Fares Naga** — [LinkedIn](https://www.linkedin.com/in/fares-naga) · [GitHub](https://github.com/Fares7-coder)
