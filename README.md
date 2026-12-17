# Symbolic Regression for CD34+ Apheresis Blood Volume

Summer research project (2026), FCFM, Universidad Autónoma de Nuevo León (UANL).

## Goal

Find a compact, explicit formula that predicts the **total blood volume to process (WB, liters)** during a CD34+ stem-cell apheresis, using symbolic regression ([PySR](https://github.com/MilesCranmer/PySR)) on real hospital data, and compare it against a standard linear regression baseline.

## Main result

PySR (operators `+ - * /` only) selected this complexity-9 formula from the Pareto front:

$$WB = \text{DonorHeight} \times \left[(\text{DonorWeight} - \text{CD34}^+/\mu L_{\text{day 5}}) \times 0.040 + 9.351\right]$$

**Hold-out test set (80/20 split, n = 22):**

| Model | Test R² | RMSE (L) |
|---|---|---|
| Linear regression (35 coefficients) | **0.567** | **4.43** |
| PySR formula (3 variables) | 0.526 | 4.63 |

On the single test split the linear model scores higher. Across **5-fold cross-validation**, however, the symbolic formula is much more stable:

| Model | 5-fold CV R² (mean ± std) |
|---|---|
| Linear regression | −0.55 ± 1.71 |
| PySR | 0.37 ± 0.21 |

With ~110 samples and 35 features, the linear model overfits and is unstable from fold to fold, while the 3-variable formula generalizes more consistently. That trade-off, a much smaller model with more stable out-of-sample error, is the main finding.

### Limitations

- **Small dataset:** 110 usable procedures from a single hospital, a single year.
- **Formula is not stable across seeds/folds.** Different PySR runs return different expressions; the variables that recur are donor height (positive effect) and CD34+/µL on day 5 (negative effect).
- **Units are mixed** (kg minus cells/µL), so the formula is a fitted empirical expression, not a physical or biological model.
- **Not a clinical tool.** The results are exploratory and have not been validated prospectively.
- The theoretical volume formula from the clinical reference (Roig, NMDP webinar) can't be evaluated directly here: it needs the target CD34+ dose and the collection efficiency (CE2), which are either missing or leak the target. M4 includes only a rough approximation of it.

## Pipeline

| Step | Notebook | What it does |
|---|---|---|
| M1 | `notebooks/M1_poc_synthetic.ipynb` | Proof of concept: PySR recovers `y = 2x² − 3x + 1` from noisy synthetic data |
| M2 | `notebooks/M2_data_prep.ipynb` | Loading, numeric parsing, leakage removal, categorical encoding |
| M3 | `notebooks/M3_pca.ipynb` | Correlation heatmap and PCA loadings, used **only to spot redundant variables** (44 → 35 features) |
| M4 | `notebooks/M4_symbolic_regression.ipynb` | PySR on the original variables, Pareto front, linear baseline, 5-fold CV and multi-seed robustness |

### Data preparation (M2)

- 116 procedures × 91 columns.
- 58 columns dropped: identifiers, **target leakage** (collection efficiency `CE2%`, harvest `COSECHA*` and post-procedure `POST*` measurements) and post-transplant outcomes.
- 33 remaining columns → 45 after one-hot encoding → 110 rows after dropping missing values.

### Modeling (M4)

- 80/20 train/test split (`random_state=42`), 88 / 22 rows.
- PySR with binary operators only (`+ - * /`), `niterations=50`, `populations=20`, deterministic mode.
- Baseline: scikit-learn `LinearRegression` on the same 35 features.

Genetic programming is provided by PySR. This project's work is the data pipeline, leakage analysis, feature selection, experiment design and evaluation.

## Project structure

```
.
├── notebooks/            # One notebook per milestone (run in order)
├── src/
│   ├── m2_data_prep/     # loader, cleaning, leakage, encoding
│   ├── pca_analysis.py
│   └── symbolic_regression.py
├── scripts/
│   └── build_df_clean.py # Runs the full M2 pipeline from the command line
├── docs/
│   ├── plan_proyecto_regresion_simbolica.md   # Project plan (Spanish)
│   └── diccionario_variables.md               # Data dictionary (Spanish)
├── pyproject.toml
└── uv.lock
```

`data/` and `outputs/` are git-ignored; the clinical data is not distributed with this repository.

## How to run

**Requirements:** Python ≥ 3.14, [uv](https://docs.astral.sh/uv/), and Julia (PySR installs it automatically on first use).

```bash
git clone https://github.com/RobertoSan04/clinical-symbolic-regression.git
cd clinical-symbolic-regression
uv sync
```

Place the dataset at `data/raw/2025 CPH.xlsx` (sheet `Hoja1`, target column `Processed WB (liters)`). Then either run the notebooks in order:

```bash
uv run jupyter notebook
```

or build the clean dataset from the command line and continue with M3/M4:

```bash
uv run python scripts/build_df_clean.py --data "data/raw/2025 CPH.xlsx"
# writes data/processed/df_clean.csv
```

## Dataset

116 CD34+ apheresis procedures from a university hospital in Monterrey, Mexico (2025). See `docs/diccionario_variables.md` for a description of all 91 original columns and why each dropped column was removed. The data is not public.

## Main dependencies

- [PySR](https://github.com/MilesCranmer/PySR): symbolic regression (genetic programming backend in Julia)
- pandas, scikit-learn, matplotlib
