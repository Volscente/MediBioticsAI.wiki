# Configuration
- `healthcare_classification_config.yaml` - Include configuration for the Healthcare Classification model

# Notebooks
## healthcare_classification
- `healthcare_dataset_eda.ipynb` - Perform an Exploratory Data Analysis over the Healthcare Dataset, in order to understand what kind of data are available and discover potential patterns.

# src
## logging_module
### logging_module
- `get_logger` - Retrieve a Logger object for logging purposes
- `log_configuration.yaml`- Configurations for the function `src/logging_module/logging_module.get_logger`

## general_utils
### general_utils
- `read_configuration` - Read and return the specified configuration file from the 'configuration' folder

# tests
## test_general_utils.py
- `test_read_configuration` - Test the function src.general_utils.general_utils.read_configuration by reading test configuration entries
- `test_read_configuration_exception` - Test the exceptions to the function src.general_utils.general_utils.read_configuration

## test_logging_module.py
- `test_get_logger` - Test the function src.logging_module.logging_module.get_logger
- `test_read_configuration_exception` - Test the exceptions to the function src.general_utils.general_utils.read_configuration