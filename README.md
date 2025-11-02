
Jupyter Book: Predicting 30-day Patient Readmission Risk

Structure:
- _config.yml, _toc.yml : Jupyter Book config
- intro.md, problem_scope.md, data_strategy.md, deployment.md, ethics_and_compliance.md, appendix.md
- preprocessing.ipynb, modeling.ipynb

To build locally:
1. Install jupyter-book: pip install -U jupyter-book
2. From this folder run: jupyter-book build .
3. Open the generated _build/html/index.html

This package is for educational/demo purposes only. Do not use with real PHI without proper approvals.
