# housing-regression

## Overview
- Task Type: supervised
- Data Type: tabular
- Deployment: all

## Quick Start
```bash
./setup.sh
conda activate housing-regression
dvc repro
mlflow ui
```

## Project Structure
```
├── data/
├── src/
│   ├── data_loaders/
│   └── deployment/
├── training/
├── scripts/
├── notebooks/
└── great_expectations/
```

## MLflow Tracking
- Experiment: housing-regression-exp
- Model Registry: housing-regression-model
- Tracking URI: http://localhost:5001

## CI/CD
This project uses GitHub Actions. On pull requests to main it runs quality checks, data validation, training and evaluation, and on main it can promote the model.

## Customization
1. Update params.yaml with your hyperparameters
2. Modify training/train.py with your model
3. Configure Great Expectations for data validation