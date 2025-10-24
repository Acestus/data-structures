# Python Dev Container Setup

This repository includes a dev container configuration that provides a complete Python development environment.

## What's Included

- **Python 3.11** - Latest stable Python version
- **Virtual Environment** - Automatically created at `.venv`
- **VS Code Extensions**:
  - Python extension for IntelliSense and debugging
  - Pylance for advanced language features
  - Python Debugger for debugging support

## Getting Started

1. **Open in Dev Container**:
   - Install the "Dev Containers" extension in VS Code
   - Open this folder in VS Code
   - When prompted, click "Reopen in Container" or use `Ctrl+Shift+P` → "Dev Containers: Reopen in Container"

2. **Install Dependencies**:
   ```bash
   # Activate the virtual environment (should be automatic)
   source .venv/bin/activate
   
   # Install packages from requirements.txt
   pip install -r requirements.txt
   ```

3. **Verify Setup**:
   ```bash
   # Check Python version
   python --version
   
   # Check virtual environment
   which python
   ```

## Adding Python Packages

Add any required packages to `requirements.txt` and run:
```bash
pip install -r requirements.txt
```

## Development

The dev container automatically:
- Creates a Python virtual environment in `.venv`
- Installs essential Python extensions
- Configures VS Code settings for Python development
- Sets up the Python interpreter path

You can start coding immediately with full IntelliSense, debugging, and linting support!