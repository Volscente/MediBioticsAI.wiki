# Root Folder
## Configuration
* `log_configuration.yaml`- It contains configurations for the function `src/logging_module/logging_module.get_logger`

## Justfile
It includes several project-specific commands.

## .github
### workflows
* `pull_request_workflow.yml` - Workflow triggered on PRs that runs PyLint and PyTest

# src
## logging_module
### logging_module
* `get_logger` - Retrieve a Logger object for logging purposes
## general_utils
### general_utils
* `read_configuration` - Read and return the specified configuration file from the 'configuration' folder