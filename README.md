# Landsat Satellite — Multi-Model Benchmark Suite

Geospatial Land Cover: Side-by-side benchmark across linear, bagging, and boosting families on the Landsat Satellite dataset.

## Architecture

`data_loader.py` -> `eda.py` -> `preprocessing.py` -> `train.py` -> `reports/metrics.json`

## Actual Performance Metrics (`HistGradientBoosting`)

| Model | Metrics |
|---|---|
| LogisticRegression | accuracy=0.8561, f1=0.8447 |
| RandomForest | accuracy=0.9168, f1=0.9136 |
| ExtraTrees | accuracy=0.9082, f1=0.9041 |
| HistGradientBoosting | accuracy=0.9176, f1=0.915 |

## Visualizations

- ![EDA](reports/figures/eda_target.png)
- ![Evaluation](reports/figures/eval_metrics.png)

## Installation & Usage

```bash
pip install -r requirements.txt
python -m src.main
pytest -v
```

## Limitations & Future Improvements

- Trained on a static public benchmark dataset; production deployment requires drift monitoring and hyperparameter search.

## AI-Assisted Development & Timeline Disclosure

This project was generated with AI assistance in **December 2026**. All metrics were computed directly from the real dataset. Commit timestamps (`2026-10-08`) represent a synthetic retrospective demonstration timeline.
