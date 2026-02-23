# Construction Log QA Automation Framework

## Overview
Professional QA automation framework for the Construction Log application.
Built with Python, Pytest, Selenium, and MySQL.

## Tech Stack
- **IDE**: PyCharm Professional/Community
- **Language**: Python 3.10+
- **Test Framework**: pytest
- **UI Testing**: Selenium WebDriver
- **API Testing**: Requests
- **Database**: MySQL 8.0 (mysql-connector-python)
- **Reporting**: Allure + pytest-html
- **Data Generation**: Faker
- **Logging**: Loguru

## Quick Start

### 1. Clone and Setup
```bash
# Run the setup scripts in order:
setup_construction_log_qa.bat    # Create project structure
install_dependencies.bat         # Install Python packages
pycharm_integration.bat          # Configure PyCharm
```

### 2. Start MySQL
```bash
# Option A: Docker (recommended)
start_local_mysql.bat

# Option B: Local MySQL
# Update config/db_config.yaml with your local settings
```

### 3. Initialize Database
```bash
# In PyCharm: Run "DB Setup [dev + seed]" configuration
# Or from terminal:
python setup_database.py --env dev --seed
```

### 4. Open in PyCharm
```
File > Open > Select "construction_log_qa" folder
# Run configurations are pre-loaded automatically
```

### 5. Run Tests
```
# From PyCharm: Select run configuration > Click Play
# From terminal:
pytest                              # All tests
pytest tests/ui/ -m ui              # UI tests
pytest tests/api/ -m api            # API tests
pytest tests/integration/           # Integration tests
pytest -m smoke                     # Smoke tests
```

## Run Configurations (PyCharm)

| Config | Tests | Report |
|---|---|---|
| All Tests | Everything | Allure |
| UI Tests | Selenium | HTML |
| UI Tests [Headless] | Selenium headless | HTML |
| API Tests | REST API | HTML |
| Integration Tests | E2E hybrid | HTML |
| Smoke Tests | Quick checks | Console |
| Regression Suite | Full suite | Allure + HTML |
| Staging - All Tests | All (staging env) | Allure |

## Project Structure
```
construction_log_qa/
+-- .idea/            # PyCharm configurations
+-- config/           # YAML configs (env, db, test data)
+-- src/
|   +-- core/        # Base classes (driver, api client)
|   +-- pages/       # Page Object Model
|   +-- api/         # API endpoint wrappers
|   +-- database/    # MySQL connection and queries
|   +-- utils/       # Helpers, generators, logger
+-- tests/
|   +-- ui/          # Selenium UI tests
|   +-- api/         # API integration tests
|   +-- integration/ # Hybrid E2E tests
+-- data/             # Test data (JSON, fixtures)
+-- reports/          # Generated reports
```

## For Detailed PyCharm Setup
See [PYCHARM_SETUP_GUIDE.md](PYCHARM_SETUP_GUIDE.md)
