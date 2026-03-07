# Telecom X Churn Prediction Project

This project aims to develop predictive models to forecast customer churn for Telecom X. The analysis will help identify key factors contributing to customer cancellations and provide strategic insights for improving customer retention.

## Project Structure

```
telecomx-churn-prediction
├── data
│   └── raw
│       └── .gitkeep
├── notebooks
│   └── exploratory_analysis.ipynb
├── src
│   ├── __init__.py
│   ├── extraction
│   │   ├── __init__.py
│   │   └── data_loader.py
│   ├── preprocessing
│   │   ├── __init__.py
│   │   ├── cleaning.py
│   │   ├── feature_engineering.py
│   │   └── transformations.py
│   ├── models
│   │   ├── __init__.py
│   │   ├── logistic_regression.py
│   │   ├── random_forest.py
│   │   ├── xgboost_model.py
│   │   └── model_selector.py
│   ├── evaluation
│   │   ├── __init__.py
│   │   ├── metrics.py
│   │   └── visualizations.py
│   ├── insights
│   │   ├── __init__.py
│   │   ├── churn_drivers.py
│   │   └── recommendations.py
│   └── pipeline.py
├── tests
│   ├── __init__.py
│   ├── test_data_loader.py
│   ├── test_cleaning.py
│   ├── test_feature_engineering.py
│   └── test_models.py
├── reports
│   └── .gitkeep
├── configs
│   └── model_config.yaml
├── requirements.txt
├── setup.py
├── .gitignore
└── README.md
```

## Installation

1. Clone the repository:
   ```
   git clone https://github.com/yourusername/telecomx-churn-prediction.git
   cd telecomx-churn-prediction
   ```

2. Install the required packages:
   ```
   pip install -r requirements.txt
   ```

## Usage

1. **Data Loading**: Use the `data_loader.py` module to load and preprocess the dataset.
2. **Data Cleaning**: Clean the dataset using functions from `cleaning.py`.
3. **Feature Engineering**: Create new features and encode categorical variables with `feature_engineering.py`.
4. **Model Training**: Train different models (Logistic Regression, Random Forest, XGBoost) using the respective modules in the `models` directory.
5. **Evaluation**: Evaluate model performance using metrics from `metrics.py` and visualize results with `visualizations.py`.
6. **Insights**: Analyze churn drivers and generate recommendations using the `insights` modules.

## Notebooks

The `notebooks/exploratory_analysis.ipynb` file contains exploratory data analysis (EDA) to visualize and understand the dataset, including correlations and distributions relevant to customer churn.

## Contributing

Contributions are welcome! Please open an issue or submit a pull request for any improvements or suggestions.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.