# Renewable generation and energy optimisation

This project uses daily electricity demand, generation and market-price data to study how renewable generation, battery storage and hydrogen production can cover electricity shortfalls and generate revenue. The optimisation notebooks are in [models/](models/) and the input and sensitivity CSVs are in [data/](data/).

| Notebook | Purpose |
| --- | --- |
| [Tier 1](models/Tier1.ipynb) | Prepares daily model inputs and optimises how wind generation and grid surplus are used to meet electricity demand, charge batteries or produce hydrogen. Tests sensitivity to hydrogen prices and battery capital costs. |
| [Tier 2A](models/Tier2A.ipynb) | Uses daily onshore wind, offshore wind and solar capacity factors to compare investment and operating scenarios for renewables, batteries, electrolysers and hydrogen storage. The objective includes annualised capital costs. |

## Requirements and setup

Use Python 3.12. The notebooks were saved with Python 3.12.11. From the repository root, run the following in PowerShell to create an environment and install the notebook dependencies.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install jupyterlab pandas numpy matplotlib xpress
.\.venv\Scripts\python.exe -m jupyter lab
```

Select a notebook kernel that uses the same Python environment.

### FICO Xpress licence

Both optimisation notebooks require a FICO Xpress licence that can solve the full model. The `xpress` Python package includes a size-limited Community licence. Use an academic licence, if eligible, or another full licence for the full datasets. If Xpress reports that the problem has too many rows and columns, check which licence the kernel is using. [FICO guidance on the Community limit and academic licences](https://community.fico.com/discussions/fico-xpress-optimization-forum/how-to-obtain-an-unlimitted-license-of-interface-python-xpress-solver-/763)

If you received a licence file, keep it outside the repository. In a fresh kernel, run this cell before building or solving the model, using the path to your licence file. [FICO Python licence setup](https://community.fico.com/blog/fico-xpress-optimization-blog/from-code-to-container-deploying-fico%C2%AE-xpress-python-applications-with-dockerfil/9299)

```python
import xpress as xp

xp.init(r"C:\path\to\xpauth.xpr")
```

## Running the notebooks

1. Open the optimisation notebooks from `models/`. Their kernel working directory should be `models/` so that `../data/` resolves to the checked-in [data directory](data/).
2. Run [Tier 1](models/Tier1.ipynb) to rebuild the model input and sensitivity results. It writes `model_input.csv` and the three `sens_*.csv` files to its working directory.
3. Run [Tier 2A](models/Tier2A.ipynb) using the checked-in `data/model_input.csv`, or copy a freshly generated `models/model_input.csv` into `data/` if you want Tier 2A to use it.

