# Python Environment Setup Guide

## Requirements
- Python
- Git
- PowerShell

## Create Virtual Environment
``powershell
python -m venv .venv
`` 

## Activate
``powershell
.\.venv\Scripts\Activate.ps1
`` 

## Install Dependencies
``powershell
pip install -r requirements.txt
`` 

## Best Practices
- Use virtual environments.
- Keep dependencies documented.
- Never commit API keys or secrets.
