# Configuration
- `healthcare_classification_config.yaml` - Include configuration for the Healthcare Classification model

# Data
## raw
- `healthcare_dataset.csv` - Dataset of patient information and related test results

# Notebooks
## healthcare_classification
- `healthcare_dataset_eda.ipynb` - Perform an Exploratory Data Analysis over the Healthcare Dataset, in order to understand what kind of data are available and discover potential patterns.
- `model_training.ipynb` - Prepare the Training Dataset and experiment with different models for automatically predict the Test Results based on a list of patient's features.

# src
## data_preparation
### data_preparation.py
- `HealthcareDataPreparation` - The class implements a Training Data Preparation pipeline which involves standard data preparation techniques like imputation, normalisation and standardisation

### data_preparation_utils.py
- `build_numerical_data_pipeline_steps` - Build numerical data transformations steps based on the configuration in 'numerical_data_transformations'
- `build_categorical_data_pipeline_steps` - Build categorical data transformations steps based on the configuration in 'categorical_data_transformations'

## logging_module
### logging_module.py
- `get_logger` - Retrieve a Logger object for logging purposes
- `log_configuration.yaml`- Configurations for the function `src/logging_module/logging_module.get_logger`

## general_utils
### general_utils.py
- `read_configuration` - Read and return the specified configuration file from the 'configuration' folder

# tests
## conftest.py
- `fixture_numerical_data_transformations` - Fixture for a Dictionary Numerical Data Transformations
- `fixture_categorical_data_transformations` - Fixture for a Dictionary Categorical Data Transformations

## test_data_preparation.py
- `test_build_numerical_data_pipeline_steps` - Test src.data_preparation.data_preparation_utils.build_numerical_data_pipeline_steps by checking the correct instance of data pipelines step objects
- `test_build_categorical_data_pipeline_steps` - Test src.data_preparation.data_preparation_utils.build_categorical_data_pipeline_steps by checking the correct instance of data pipelines step objects


## test_general_utils.py
- `test_read_configuration` - Test the function src.general_utils.general_utils.read_configuration by reading test configuration entries
- `test_read_configuration_exception` - Test the exceptions to the function src.general_utils.general_utils.read_configuration

## test_logging_module.py
- `test_get_logger` - Test the function src.logging_module.logging_module.get_logger
- `test_read_configuration_exception` - Test the exceptions to the function src.general_utils.general_utils.read_configuration