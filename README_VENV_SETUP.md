# Virtual Environment Setup Guide

This guide will help you set up a Python virtual environment for the Expense Tracker project.

## Quick Start

### Option 1: Automated Setup (Recommended)

**For Windows Command Prompt:**
```batch
setup_venv.bat
```

**For PowerShell:**
```powershell
.\setup_venv.ps1
```

If you get a PowerShell execution policy error, run this first:
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### Option 2: Manual Setup

1. **Navigate to the project directory:**
   ```batch
   cd "C:\Users\SATYAM VISHWAKARMA\OneDrive\Desktop\expense-tracker\expense-tracker"
   ```

2. **Create the virtual environment:**
   ```batch
   python -m venv venv
   ```

3. **Activate the virtual environment:**
   
   **Command Prompt:**
   ```batch
   venv\Scripts\activate.bat
   ```
   
   **PowerShell:**
   ```powershell
   .\venv\Scripts\Activate.ps1
   ```
   
   **Git Bash:**
   ```bash
   source venv/Scripts/activate
   ```

4. **Install dependencies:**
   ```batch
   pip install -r requirements.txt
   ```

5. **Verify installation:**
   ```batch
   pip list
   ```

## Expected Dependencies

After installation, you should have:
- Flask 3.1.3
- Werkzeug 3.1.6
- pytest 8.3.5
- pytest-flask 1.3.0

## Daily Usage

### Activating the Virtual Environment

Every time you work on this project, activate the virtual environment first:

**Command Prompt:**
```batch
venv\Scripts\activate.bat
```

**PowerShell:**
```powershell
.\venv\Scripts\Activate.ps1
```

**Git Bash:**
```bash
source venv/Scripts/activate
```

You'll see `(venv)` prefix in your terminal when it's activated.

### Running the Flask App

After activating the venv:
```batch
python app.py
```

### Deactivating the Virtual Environment

When you're done working:
```batch
deactivate
```

## Troubleshooting

### Python not found
- Install Python from https://www.python.org/
- Make sure Python is added to your PATH during installation

### PowerShell execution policy error
Run PowerShell as Administrator and execute:
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### venv already exists
If you need to recreate the venv:
1. Delete the `venv` folder
2. Run the setup script again

### Permission errors
- Run your terminal as Administrator
- Or change the installation location if you don't have write permissions

## Next Steps

After setting up the venv:
1. Activate the virtual environment
2. Run `python app.py` to start the Flask development server
3. Open http://127.0.0.1:5000/ in your browser
4. Start developing!
