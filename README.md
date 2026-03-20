# UV Package Manager Assignment

## Task Overview

This project demonstrates the usage of UV (Ultra-fast Python package manager) for managing dependencies, virtual environments, and reproducible builds in Python.

The goal of this assignment is to explore UV's performance, compare it with traditional tools like pip, and understand modern Python dependency management.

---

## Installation

### 1. Install UV
```bash
pip install uv
```

### 2. Initialize Project
```bash
uv init uv-practice
cd uv-practice
```

---

## Dependency Management

### Add Dependencies
```bash
uv add openai pydantic fastapi
```

### Remove Dependency
```bash
uv remove fastapi
```

### Add Development Dependency
```bash
uv add ipykernel --dev
```

---

## Virtual Environment
UV automatically creates a virtual environment:

```
.venv/
```

### Activate Manually (Optional)
```bash
.venv\Scripts\activate   # Windows
```

---

## Lock File (Reproducible Builds)
UV generates a lock file automatically:
```
uv.lock
```

This ensures:
 * Same dependencies across environments
 * Reproducible builds
 * Faster installs

---

## Migrating requirements.txt
To install dependencies from an existing file:
```bash
uv pip install -r requirements.txt
```

---

## Benchmark: UV 

### UV Installation Speed
```bash
uv pip install -r requirements.txt
```
Result:
```
Audited 44 packages in 90ms
```

---

### Pip Installation Speed
```bash
pip install -r requirements.txt
```
Result:
```
~10 seconds (example)
```

---

### Comparison

| Tool | Time Taken     |
| ---- | -------------- |
| pip  | ~10 sec        |
| uv   | 0.09 sec       |

---

## Key Advantages of UV

 * Extremely fast (written in Rust)
 * Unified tool (replacement for pip, pip-tools, virtualenv)
 * Built-in lock file support
 * Easy dependency management
 * Simplified workflow

---

## Project Structure
```
uv-practice/
│── .venv/
│── pyproject.toml
│── uv.lock
│── requirements.txt
│── main.py
│── README.md
```

---

## Git Setup & Commands

### Initialize Git Repository
```bash
git init
```

### Add Remote Repository
```bash
git remote add origin https://github.com/Ashu11122000/uv-Practice.git
```

### Verify Remote
```bash
git remote -v
```

### Add Files to Staging
```bash
git add .
```

### Commit Changes
```bash
git commit -m "Initial commit - UV practice task"
```

### Push to GitHub
```bash
git push origin main
```

---

## Notes

 * If you see warnings like:
``` 
 * LF will be replaced by CRLF
```

This is normal on Windows (line ending conversion).

---

## Commands Summary

| Task                      | Command                              |
| ------------------------- | ------------------------------------ |
| Install UV                | `pip install uv`                     |
| Initialize project        | `uv init`                            |
| Add dependency            | `uv add package_name`                |
| Remove dependency         | `uv remove package_name`             |
| Install from requirements | `uv pip install -r requirements.txt` |
| Add dev dependency        | `uv add package --dev`               |
| Initialize git            | `git init`                           |
| Push to GitHub            | `git push origin main`               |

---

## Conclusion

UV significantly improves Python dependency management by providing:

* Faster installations 
* Reproducible environments 
* Simpler workflow 

It is a strong modern alternative to pip.