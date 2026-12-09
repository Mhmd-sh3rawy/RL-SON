# Contributing to RL-SON

Thank you for contributing to **RL-SON**. Please follow the workflow below so changes remain reproducible and verified.

## 1. Fork & Clone

1. Fork `Mhmd-sh3rawy/RL-SON` to your GitHub account.
2. Clone your fork locally:

    git clone https://github.com/<your-username>/RL-SON.git
    cd RL-SON

## 2. Environment Setup

Install the project dependencies and editable package:

    pip install -r requirements.txt fastapi "uvicorn[standard]"
    pip install -e . --no-deps

## 3. Run the Test Suite

Verify all 84 automated tests pass before opening a pull request:

    PYTHONPATH=. pytest -q

*(If running on Google Colab or Python 3.13, ensure `numpy`, `pandas`, and `scikit-learn>=1.9.0` are up to date.)*

## 4. Guidelines

- Do **not** re-run or overwrite frozen final test artifacts (`results/runs/phase_r_final.txt` or `models/`).
- Keep commit messages concise (under 50 characters) and describe what changed.
- Open a pull request targeting `Mhmd-sh3rawy/RL-SON:main`.
