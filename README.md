# Association Rules Mining at Large Scale: Instacart Market Basket Analysis

Data Mining project, Master in Data Engineering and Artificial Intelligence (IDIA).

## 1. Project overview

This project mines association rules from the Instacart Market Basket Analysis
dataset (Kaggle) and studies how the results change with the level of
granularity and with the algorithm used.

### Research questions

1. How does the granularity level (department, aisle, product) affect the discovered association rules?
2. How do Apriori and FP-Growth behave when the minimum support threshold decreases?
3. Are rules with high lift but very low support genuinely useful, or simply noise?
4. Which products are most frequently added first to a basket, and which products tend to follow them?

## 2. Dataset

Source: https://www.kaggle.com/c/instacart-market-basket-analysis

| File | Description |
|---|---|
| `orders.csv` | One row per order (order_id, user_id, eval_set, ...) |
| `order_products__prior.csv` | Products contained in prior orders (order_id, product_id, add_to_cart_order, reordered) |
| `order_products__train.csv` | Products contained in train orders |
| `products.csv` | Product catalogue with aisle_id and department_id |
| `aisles.csv` | Aisle labels |
| `departments.csv` | Department labels |

The raw files are **not** included in this repository (size and licence).
Download them from Kaggle and place them in `data/raw/`.

## 3. Repository structure

```
instacart-association-rules/
├── data/
│   ├── raw/            # original Kaggle CSV files (read-only, not versioned)
│   └── processed/      # cleaned data and transaction files (generated)
├── notebooks/
│   └── instacart_association_rules.ipynb   # main deliverable
├── src/
│   ├── config.py       # paths, minsup grid, random seed
│   ├── prep.py         # cleaning and transaction construction
│   └── benchmark.py    # time and memory measurement helpers
├── results/            # benchmark tables, itemsets, rules (generated)
├── figures/            # figures used in the report (generated)
├── report/             # scientific report (CRISP-DM)
├── requirements.txt
└── README.md
```

## 4. Setup

```bash
# 1. Create and activate a virtual environment
python -m venv .venv

# Windows (PowerShell)
.venv\Scripts\Activate.ps1
# macOS / Linux
source .venv/bin/activate

# 2. Install dependencies
pip install -r requirements.txt
```

Then place the six CSV files in `data/raw/` and open the notebook in
VS Code, Jupyter, or Google Colab. Select the `.venv` kernel.

## 5. How to run

1. Check the paths and parameters in `src/config.py`.
2. Open `notebooks/instacart_association_rules.ipynb`.
3. Run all cells from top to bottom ("Restart kernel and run all").

Intermediate outputs are saved in `data/processed/` and `results/`, so a long
step does not need to be recomputed after a crash.
