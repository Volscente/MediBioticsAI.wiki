# Configuration
- `healthcare_classification_config.yaml` - Include configuration for the Healthcare Classification model
- `test_config.yaml` - It includes configurations for the test suite

# Data
## raw
- `healthcare_dataset.csv` - Dataset of patient information and related test results

# Notebooks
## healthcare_classification
- `healthcare_dataset_eda.ipynb` - Perform an Exploratory Data Analysis over the Healthcare Dataset, in order to understand what kind of data are available and discover potential patterns.
- `model_training.ipynb` - Prepare the Training Dataset and experiment with different models for automatically predict the Test Results based on a list of patient's features.

# Scripts
- `pylint_lint.sh` - Run PyLint with specific plugins loaded and message template
- `sqlfluff_lint_and_fix.sh` - First fix and then lint BigQuery SQL Queries

# src
## data_preparation
### data_preparation.py
- `HealthcareDataPreparation` - The class implements a Training Data Preparation pipeline which involves standard data preparation techniques like imputation, normalisation and standardisation

### data_preparation_utils.py
- `build_numerical_data_pipeline_steps` - Build numerical data transformations steps based on the configuration in 'numerical_data_transformations'
- `build_categorical_data_pipeline_steps` - Build categorical data transformations steps based on the configuration in 'categorical_data_transformations'

## general_utils
### general_utils.py
- `read_configuration` - Read and return the specified configuration file from the 'configuration' folder

## logging_module
### logging_module.py
- `get_logger` - Retrieve a Logger object for logging purposes
- `log_configuration.yaml`- Configurations for the function `src/logging_module/logging_module.get_logger`

## model_training
### model_training.py
- `ModelTrainer` - The class implements a Model Training pipeline, which involves standard model training pipeline bundle, estimator fit and evaluation.

### `model_training_utils.py`
- `compute_regression_metrics` - Compute regression given metrics
- `compute_multi_classification_metrics` - Compute multi classification metrics


# tests
## conftest.py
- `fixture_numerical_data_transformations` - Fixture for a Dictionary Numerical Data Transformations
- `fixture_categorical_data_transformations` - Fixture for a Dictionary Categorical Data Transformations
- `fixture_regression_metrics` - Fixture for regression metrics list
- `fixture_multi_classification_metrics` - Fixture for multi-classification metrics list

## test_data_preparation.py
- `test_build_numerical_data_pipeline_steps` - Test src.data_preparation.data_preparation_utils.build_numerical_data_pipeline_steps by checking the correct instance of data pipelines step objects
- `test_build_categorical_data_pipeline_steps` - Test src.data_preparation.data_preparation_utils.build_categorical_data_pipeline_steps by checking the correct instance of data pipelines step objects


## test_general_utils.py
- `test_read_configuration` - Test the function src.general_utils.general_utils.read_configuration by reading test configuration entries
- `test_read_configuration_exception` - Test the exceptions to the function src.general_utils.general_utils.read_configuration

## test_logging_module.py
- `test_get_logger` - Test the function src.logging_module.logging_module.get_logger
- `test_read_configuration_exception` - Test the exceptions to the function src.general_utils.general_utils.read_configuration

## test_model_training.py
- `test_compute_regression_metrics` - This function tests the function `src.model_training.model_training_utils.compute_regression_metrics` whether the regression metrics are calculated correctly
- `test_compute_multi_classification_metrics` - This function tests the function `src.model_training.model_training_utils.compute_multi_classification_metrics` whether the multi-classification metrics are calculated correctly.
