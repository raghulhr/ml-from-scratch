# ml-from-scratch

This repository documents my journey of learning **Machine Learning from scratch**.
The goal is NOT to jump into frameworks immediately, but to understand:

- How Python is set up
- How environments work
- How data is represented
- How learning actually happens mathematically

This README is written **step by step** so that future-me can come back,
read it from top to bottom, and rebuild everything from memory.

---

## Philosophy

- No magic
- No shortcuts
- No blind copy-paste
- Every step must make sense

If something feels confusing, we slow down.

---

## Step 0 — Prerequisites

Installed on the system:
- Miniconda
- PyCharm
- Git

We intentionally use:
- **Conda** for Python environments
- **pyproject.toml** for dependency definition
- **Git** for memory & checkpoints

---

## Step 1 — Project Creation

A folder named:
ml-from-scratch

was created and opened in PyCharm.

At this stage:
- No Python files
- No virtual environment
- No dependencies

This is a clean slate.

---

## Step 2 — Python Environment (Conda)

We create a Conda environment **outside the project folder**.

Command used:

```bash
conda create -n ml-from-scratch python=3.10
conda activate ml-from-scratch 
```
---

## Step 3 Important notes:

PyCharm is configured to use the Conda environment:
```bash
miniconda3/envs/ml-from-scratch/bin/python
```

This ensures:
- Terminal
- PyCharm run button
- Installed packages
all use the same Python.

---

## Step 4 — Dependency Definition (pyproject.toml)
We use pyproject.toml as the single source of truth for dependencies.
Current content:

```toml
[project]
name = "ml-from-scratch"
version = "0.1.0"
description = "Machine learning from scratch"
requires-python = ">=3.10"

dependencies = []
```

Notes:
- No dependencies added yet
- This file WILL be committed
- This file helps future reproduction