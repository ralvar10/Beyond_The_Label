ITCS 3156 | Fall 2026 | Ramiro Alvarez-Cruz

## Reproduce the project
1. Extract this ZIP and open the extracted project folder in VS Code. Install the Python and Jupyter extensions.
2. Download `items.parquet` from the [Luxury Resale Catalog](https://huggingface.co/datasets/The-data-company/Luxury-Resale-Catalog/tree/main) and place it in `data/`. The original catalog is not bundled. Use the version with 934,815 rows and 19 columns to reproduce the reported experiment; if the repository has changed, results may differ.
3. Create an environment with Python 3.11 and install dependencies:

```bash
conda create -n fashion-ml python=3.11 -y
conda activate fashion-ml
python -m pip install -r requirements.txt
python -m ipykernel install --user --name fashion-ml --display-name "Python (Fashion ML)"
```

4. Select the `fashion-ml` kernel and run notebooks in order, from the project root or `notebooks/` directory. Run each notebook from top to bottom.

- `01_exploration.ipynb`: catalog statistics, figures, filtered Parquet file.
- `02_preprocessing.ipynb`: feature engineering, 50,000-item sample, fixed training/test split and preprocessing artifacts.
- `03_model_training.ipynb`: validation, optimization, held-out evaluation and saved models/predictions. Random Forest tuning is computationally intensive.
- `04_results.ipynb`: residuals, feature importance and subgroup analysis.

Saved notebook outputs, figures and result CSVs are included for inspection without retraining. Large original/derived datasets and fitted model binaries are intentionally omitted; notebooks regenerate them. Do not load untrusted joblib files. The requirements list contains the direct dependencies pinned to versions recorded in the original environment (Python 3.11.16). Execution on another machine has not been tested. Runtime columns in the original CSVs are not directly comparable because tuned models were already fitted.

## Results
The selected optimized log-target Random Forest attained test MAE $171.33, RMSE $520.09 and R² 0.2792 on 10,000 observations. The target is displayed listing price, not confirmed sale proceeds. See report for details and limitations encountered.

## Source
The Data Company, Luxury Resale Catalog, Hugging Face. Dataset access and reuse remain subject to the source terms.
