# Virtual Environment - What Is It and Why Do We Need It?

A virtual environment is a **separate folder for one project**. It has its own Python and its own packages. So the packages of one project don't mix with other projects or with the Python installed on your computer.

---

## 1. The Problem (Without a Virtual Environment)

Normally, `pip install` puts every package in **one common place**. All projects on your computer use this same place.

```text
Project A  ──needs──►  openai==1.0
Project B  ──needs──►  openai==2.14
                         │
           Global Python can keep only ONE version
                         ▼
               One of the projects will break
```

- **Version clash:** two projects can't use two different versions of the same package.
- **Too many packages:** over time, global Python gets full of packages, and you don't remember why you installed them.
- **"It works on my laptop":** you don't know which packages your project really needs, so it doesn't run on your friend's laptop.
- **Permission problems:** installing in system Python may ask for admin access. It can also break some OS tools that use the same Python.

---

## 2. The Solution (With a Virtual Environment)

Every project gets **its own box** of packages.

```text
Project A/                     Project B/
└── .venv/                     └── .venv/
    └── openai==1.0                └── openai==2.14

Both work, because one project can't see the other project's packages.
```

---

## 3. What Is Inside the `.venv` Folder?

```
.venv/
├── Scripts/            # Windows: python.exe, pip.exe, activate scripts  (bin/ on macOS / Linux)
├── Lib/site-packages/  # All packages of THIS project are stored here (lib/ on macOS / Linux)
└── pyvenv.cfg          # Tells which main Python was used to make this venv
```

- `Scripts/` (or `bin/`) — this venv's own `python` and `pip`.
- `site-packages/` — when the venv is active, `pip install` / `uv add` saves packages here.
- `pyvenv.cfg` — a small file that tells which Python version made this venv.

> **Never push the `.venv` folder to git.** Put it in `.gitignore`. Share `requirements.txt` or `pyproject.toml` instead. Others can make their own venv from that file.

---

## 4. How Does Activation Work?

```bash
# Windows (PowerShell or cmd)
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate
```

> **Note:** `Scripts/` has two different files, `activate` (no extension, for bash) and `activate.ps1` (for PowerShell). In PowerShell, plain `.venv\Scripts\activate` runs `activate.ps1` on its own. `uv` names the file `activate.ps1` and `python -m venv` names it `Activate.ps1`, but Windows doesn't care about uppercase or lowercase, so both work.

- Activation puts `.venv/Scripts` (or `.venv/bin`) **at the top of your PATH**.
- So when you type `python` or `pip`, the venv's version runs, not the global one.
- Your terminal shows `(.venv)` at the start, so you know it is active.
- `deactivate` removes it from PATH, and you go back to global Python.

To check which Python is running:

```bash
# Windows
where python

# macOS / Linux
which python
```

The first path should be inside `.venv`.

---

## 5. Types of Virtual Environment Tools

| Tool | Type | In simple words |
| ---- | ---- | --------------- |
| `venv` | Built-in | Comes with Python 3.3+, nothing to install. Makes a basic venv. |
| `virtualenv` | Third-party | Older tool, `venv` was made from it. Faster and has some extra options. |
| `pipenv` | Third-party | `pip` + `virtualenv` together, plus a `Pipfile` and a lock file. |
| `poetry` | Third-party | Handles venv, packages, lock file and publishing, all from `pyproject.toml`. |
| `conda` | Third-party | Can also install non-Python things (C libraries, CUDA). Mostly used in data science. |
| `uv` | Third-party (modern) | Written in Rust, very fast. One tool that does the work of `pip`, `venv`, `pyenv` and more. |

> **`pyenv` is not a venv tool.** It installs different **Python versions** (3.11, 3.12, 3.14) and lets you switch between them. `uv` can also do this with `uv python install`.

---

## 6. Old Way vs New Way (in This Folder)

| | Old Way (`pip` + `venv`) | New Way (`uv`) |
| - | ------------------------ | -------------- |
| Create venv | `python -m venv .venv` | `uv venv` (or made automatically by `uv sync` / `uv run`) |
| Install package | `pip install rich` | `uv add rich` |
| Dependency file | `requirements.txt` (made by `pip freeze`) | `pyproject.toml` + `uv.lock` |
| What gets saved | **All** packages, yours + the ones they need | Only the packages **you** added |
| Lock file | Not there by default | `uv.lock` (same versions on every machine) |
| Dev packages | No separate list | `uv add --dev pytest` |
| Run a file | First activate, then `python main.py` | `uv run main.py` (no need to activate) |
| Speed | Slow | Very fast |

- [old-way/README.md](old-way/README.md) has the `pip` + `venv` steps.
- [new-way/README.md](new-way/README.md) has the `uv` steps.

---

## 7. Golden Rules

1. **One project = one virtual environment.**
2. Name it `.venv` and keep it in the main project folder.
3. **Activate first, then install** (or use `uv run` / `uv add`, they do it for you).
4. Never push `.venv` to git. Push the dependency file.
5. If the venv gets spoiled, delete the `.venv` folder and make it again from the dependency file.

---

## Quick Reference

| Task | Old Way (`pip` + `venv`) | New Way (`uv`) |
| ---- | ------------------------ | -------------- |
| Create venv | `python -m venv .venv` | `uv venv` |
| Activate (Windows PowerShell / cmd) | `.venv\Scripts\activate` | `.venv\Scripts\activate` |
| Activate (macOS / Linux) | `source .venv/bin/activate` | `source .venv/bin/activate` |
| Install package | `pip install <package>` | `uv add <package>` |
| Save dependencies | `pip freeze > requirements.txt` | Automatic (`pyproject.toml` + `uv.lock`) |
| Install all dependencies | `pip install -r requirements.txt` | `uv sync` |
| Run a file | `python main.py` | `uv run main.py` |
| Deactivate | `deactivate` | `deactivate` |
