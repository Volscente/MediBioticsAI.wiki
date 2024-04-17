# General
## Configuration
- **config.yaml

## Justfile
It includes several project-specific commands.

## .github
- `pull_request_workflow.yml` - Workflow triggered on PRs that runs PyLint and PyTest
- `pull_request_template.md` - PR template

# src
## logging_module
### logging_module
- `get_logger` - Retrieve a Logger object for logging purposes
- `log_configuration.yaml`- Configurations for the function `src/logging_module/logging_module.get_logger`
## general_utils
### general_utils
* `read_configuration` - Read and return the specified configuration file from the 'configuration' folder