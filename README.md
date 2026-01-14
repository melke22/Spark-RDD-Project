# Spark RDD Exercises 

**Short description**

A small set of Spark RDD examples contained in a Jupyter notebook. This repo demonstrates basic RDD operations (map/filter/reduce, joins, aggregations) using a sample dataset `orders.csv`.

---

## Contents 

- `Spark_RDD.ipynb` — Jupyter notebook with exercises and annotated examples.
- `orders.csv` — Sample dataset used by the notebook.

---

## Prerequisites 🔧

- **OS:** Windows / macOS / Linux
- **Python:** 3.8+
- **Java:** JDK 8 or 11 (required by Spark)
- **Recommended packages:** `pyspark`, `pandas`, `jupyterlab` or `notebook`

Install dependencies:
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate
pip install pyspark pandas jupyterlab
```

Or create a `requirements.txt` and run:
pip install -r requirements.txt


## How to run 

1. Activate your virtual environment.
2. Start Jupyter:


jupyter lab
# or
jupyter notebook
```

3. Open `Spark_RDD.ipynb` and run cells in order. The notebook uses local Spark mode (e.g., `SparkSession.builder.master("local[*]")`) so no cluster setup is required.
4. Ensure `orders.csv` is in the same directory or update the path in the notebook if needed.

---

## Reproducing examples / Notes 

- The notebook runs Spark in local mode; memory or executor settings can be adjusted in the notebook if you run into resource limits.
- Avoid committing large datasets to the repository. For larger datasets, add them to external storage or `.gitignore`.

---

## Git & GitHub — quick push guide 

If you want to push this project to GitHub, use the following commands (replace `<your-repo-url>`):

```bash
git init
git add .
git commit -m "Initial import"
git branch -M main
git remote add origin <your-repo-url>
git push -u origin main
```

Recommended `.gitignore` entries:

```
.venv/
__pycache__/
.ipynb_checkpoints/
*.pyc
.env
.vscode/
.DS_Store
dist/
build/
*.egg-info/
*.log
.pytest_cache/
pip-wheel-metadata/
.idea/
```

## Contributing 

Feel free to open issues or PRs. Keep changes focused and add tests or explanations in the notebook when changing examples.

---

## License

This project is licensed under the **MIT License** — see the `LICENSE` file for details.

---

## Contact

If you want me to push this repo to GitHub or add `.gitignore`/`LICENSE`, tell me and I can perform those steps or guide you through them.
