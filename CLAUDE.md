# CLAUDE.md - AI Assistant Guidelines for NSEFO-TRADE

This document provides context and guidelines for AI assistants working with the NSEFO-TRADE codebase.

## Project Overview

**NSEFO-TRADE** is a Cloud Run Microservice Template built with Python and Flask. It serves as a production-ready foundation for deploying containerized Python microservices on Google Cloud Run.

**Key Features:**
- Flask web framework with Gunicorn WSGI server
- Structured JSON logging with Google Cloud Logging integration
- Automatic trace correlation for request logs
- SIGTERM/SIGINT signal handling for graceful shutdowns
- Google Cloud Build CI/CD integration
- Comprehensive unit and system testing setup

## Project Structure

```
NSEFO-TRADE/
├── app.py                  # Main Flask application entry point
├── tasks.py                # Invoke task definitions (build, test, lint, deploy)
├── requirements.txt        # Production dependencies
├── requirements-test.txt   # Development/testing dependencies
├── Dockerfile              # Container image definition (Python 3.13.5-slim)
├── Procfile                # Process declaration for Cloud Run
├── utils/                  # Utility modules
│   ├── logging.py          # Structured logging with GCP integration
│   └── metadata.py         # Google Cloud metadata service utilities
├── test/                   # Test suite
│   ├── conftest.py         # Pytest fixtures
│   ├── test_app.py         # Unit tests
│   ├── test_system.py      # Integration/system tests
│   ├── common.sh           # Cloud Build helper functions
│   └── advance.cloudbuild.yaml  # CI/CD pipeline configuration
└── .github/                # GitHub configuration
```

## Technology Stack

| Category | Technologies |
|----------|-------------|
| **Runtime** | Python 3.13 |
| **Framework** | Flask 3.0.1 |
| **WSGI Server** | Gunicorn 23.0.0 |
| **Logging** | structlog 25.1.0 |
| **Testing** | pytest 8.0.0 |
| **Task Runner** | invoke 2.0.0 |
| **Linting** | flake8 7.3.0, black 25.9.0 |
| **Infrastructure** | Docker, Google Cloud Run, Cloud Build |

## Development Commands

All development workflows use **Invoke**. Install it globally with `pip install invoke`.

### Quick Reference

```bash
# Local Development
invoke dev              # Start Flask with hot reload (FLASK_ENV=development)
invoke start            # Start Flask in standard mode
invoke setup-virtualenv # Create venv and install all dependencies

# Code Quality
invoke lint             # Run flake8 linting checks
invoke fix              # Auto-format with black and isort

# Testing
invoke test             # Run unit tests (pytest test/test_app.py)
invoke system-test      # Run integration tests (pytest test/test_system.py)

# Deployment (requires GOOGLE_CLOUD_PROJECT env var)
invoke build            # Build container using Cloud Buildpacks
invoke deploy           # Deploy to Cloud Run
```

### Environment Variables

| Variable | Purpose |
|----------|---------|
| `GOOGLE_CLOUD_PROJECT` | Required for build/deploy tasks |
| `REGION` | Cloud Run region (default: `us-central1`) |
| `GOOGLE_APPLICATION_CREDENTIALS` | Path to service account credentials for testing |
| `BASE_URL` | Deployed service URL for system tests |

## Code Conventions

### File Headers

All Python files must include the Apache 2.0 license header:

```python
# Copyright 2021 Google LLC
#
# Licensed under the Apache License, Version 2.0 (the "License");
# ...
```

### Type Annotations

Type hints are **required** on all function signatures. The codebase uses `flake8-annotations` to enforce this.

```python
# Correct
def hello() -> str:
    return "Hello, World!"

def process_data(items: List[str]) -> Dict[str, int]:
    ...

# Exception: Invoke tasks use noqa comment due to library limitation
@task
def lint(c):  # noqa: ANN001, ANN201
    ...
```

### Linter Configuration

- **Line length:** 88 characters
- **Import style:** Google
- **Formatter:** black with isort (profile=google)

Run `invoke fix` before committing to auto-format code.

### Logging Conventions

Use the structured logger from `utils/logging.py`:

```python
from utils.logging import logger

# Basic logging
logger.info("Operation completed successfully")

# Logging with custom fields
logger.info(logField="custom-entry", arbitraryField="value")
```

The logger automatically:
- Formats output as JSON for Cloud Logging
- Maps `level` to `severity` and `event` to `message`
- Adds trace correlation from `X-Cloud-Trace-Context` header

### Flask Route Patterns

```python
from flask import Flask
from utils.logging import logger

app = Flask(__name__)

@app.route("/")
def hello() -> str:
    logger.info("Request received")
    return "Hello, World!"
```

### Signal Handling

The application implements graceful shutdown handlers:
- `SIGINT` for local development (Ctrl+C)
- `SIGTERM` for Cloud Run container termination

```python
def shutdown_handler(signal_int: int, frame: FrameType) -> None:
    logger.info(f"Caught Signal {signal.strsignal(signal_int)}")
    from utils.logging import flush
    flush()
    sys.exit(0)
```

## Testing Patterns

### Unit Tests

Unit tests use pytest fixtures defined in `test/conftest.py`:

```python
import flask
from flask.testing import FlaskClient

def test_get_index(app: flask.app.Flask, client: FlaskClient) -> None:
    res = client.get("/")
    assert res.status_code == 200
```

### Fixtures

```python
@pytest.fixture
def app() -> None:
    yield flask_app

@pytest.fixture
def client(app: flask.app.Flask) -> FlaskClient:
    return app.test_client()
```

### System Tests

System tests verify the deployed service and require:
- `BASE_URL` environment variable pointing to the deployed service
- Authentication via ID token for Cloud Run services with restricted access

## Docker Configuration

The Dockerfile uses a minimal Python 3.13.5-slim base image:
- Sets `PYTHONUNBUFFERED=1` for immediate log output
- Runs Gunicorn with 1 worker and 8 threads
- Timeout set to 0 for Cloud Run instance scaling

## CI/CD Pipeline

The Cloud Build pipeline (`test/advance.cloudbuild.yaml`) executes:
1. Install dependencies
2. Setup virtual environment
3. Run linting checks
4. Run unit tests
5. Build container image
6. Push to Artifact Registry
7. Deploy to Cloud Run
8. Run system tests
9. Cleanup test resources

## Important Notes for AI Assistants

### When Adding New Routes

1. Add route handler in `app.py` with type annotations
2. Include appropriate logging statements
3. Add corresponding unit tests in `test/test_app.py`
4. Run `invoke lint` and `invoke fix` before committing

### When Adding New Dependencies

1. Add production dependencies to `requirements.txt`
2. Add dev/test dependencies to `requirements-test.txt`
3. Run `invoke setup-virtualenv` to update local environment

### When Modifying Logging

- Use `utils/logging.py` logger instance
- Do not use Python's standard `logging` module directly
- Custom fields are automatically included in JSON output

### Avoid

- Modifying the license headers
- Using print statements instead of the structured logger
- Skipping type annotations on new functions
- Committing without running `invoke lint` and `invoke fix`
- Adding routes without corresponding tests

## Quick Start for New Features

```bash
# 1. Setup environment
invoke setup-virtualenv

# 2. Start development server
invoke dev

# 3. Make changes to app.py and test/test_app.py

# 4. Run linting and fix issues
invoke fix
invoke lint

# 5. Run tests
invoke test

# 6. Commit changes
git add -A && git commit -m "feat: add new endpoint"
```
