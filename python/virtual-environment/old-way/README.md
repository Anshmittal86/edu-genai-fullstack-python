# Virtual Environment - Old Way (pip + venv)

This is the old, common way of making a virtual environment. It uses Python's built-in `venv` and `pip`.

## Setup Steps

### 1. Create a Virtual Environment

```bash
python -m venv .venv
```

`-m venv` runs Python's built-in `venv` tool. `.venv` is the name of the folder it makes.

### 2. Activate the Virtual Environment

**Windows (CMD):**
```bash
.venv\Scripts\activate
```

**Windows (PowerShell):**
```bash
.venv\Scripts\Activate.ps1
```

**macOS / Linux:**
```bash
source .venv/bin/activate
```

After this, your terminal shows `(.venv)`. Now `python` and `pip` will use the versions inside `.venv`.

> Getting the PowerShell error "running scripts is disabled"? Run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` one time, then activate again.

### 3. Install Packages

```bash
pip install rich python-dotenv openai tiktoken requests
```

The venv is active, so packages go into `.venv/Lib/site-packages`, not into global Python.

### 4. Freeze Dependencies

```bash
pip freeze > requirements.txt
```

This saves **all** installed packages with their exact versions in `requirements.txt`. It also includes the packages that your packages need.

### 5. Install from requirements.txt

When you set up the project on a new machine:

```bash
pip install -r requirements.txt
```

`-r` means pip will **read** the list from the file and install every package with the same version.

### 6. Deactivate the Virtual Environment

```bash
deactivate
```

You come out of the venv. `python` and `pip` go back to the global Python.

## File Structure

```
old-way/
├── .venv/              # Virtual environment (not pushed to git)
├── main.py             # Starting file
├── requirements.txt    # Packages with fixed versions (output of pip freeze)
└── README.md
```

## Problems With This Way

- `pip freeze` saves **all** packages (yours + the ones they need), so it is hard to know which ones you actually installed.
- No lock file by default, so different machines may get different versions.
- No separate list for dev packages and production packages.
- Installing is slower than new tools like `uv`.

> See the `new-way/` folder for the new way using `uv`, and [../README.md](../README.md) to understand what a virtual environment is.
