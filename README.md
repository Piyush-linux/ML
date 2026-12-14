# ML Practicals — Google Colab Notebooks

One notebook per practical from the course, rewritten so that **every cell runs top-to-bottom in
Google Colab** with no manual setup and no missing files.

Open a notebook in Colab with **File → Upload notebook**, or push this folder to GitHub and open it
straight from there. For the fastest path: <https://colab.research.google.com> → *GitHub* tab → paste
the repository URL → pick a notebook.

---

## Index

| # | Notebook | Covers |
|---|---|---|
| 1 | [01-Data-Preprocessing-and-Exploration.ipynb](01-Data-Preprocessing-and-Exploration.ipynb) | CSV loading, missing values, text/date clean-up, IQR outlier capping, `describe`, univariate/bivariate plots, label encoding, one-hot encoding, standard scaling, binarization |
| 2 | [02-Testing-Hypothesis-Find-S.ipynb](02-Testing-Hypothesis-Find-S.ipynb) | Find-S: most specific hypothesis, step-by-step trace, coverage check on the *EnjoySport* table |
| 3 | [03-Linear-Models.ipynb](03-Linear-Models.ipynb) | Linear regression from scratch (MSE + gradient descent), scikit-learn `LinearRegression`, polynomial features, Ridge / Lasso / ElasticNet, VIF multicollinearity, Boston housing |
| 4 | [04-Discriminative-Models.ipynb](04-Discriminative-Models.ipynb) | Logistic regression on Titanic, confusion matrix / ROC / precision-recall, class imbalance, decision-tree and XGBoost hyperparameter search, feature importance |
| 5 | [05-Generative-Models.ipynb](05-Generative-Models.ipynb) | Naive Bayes (categorical + Gaussian), Laplace smoothing, text classification, HMM forward/backward/Viterbi, discrete HMM trained with EM |
| 6 | [06-Probabilistic-Models.ipynb](06-Probabilistic-Models.ipynb) | Bayesian linear regression with Pyro (SVI) and the exact conjugate posterior, posterior predictive bands, Gaussian mixture models, BIC/AIC model selection |
| 7 | [07-Model-Evaluation-and-Tuning.ipynb](07-Model-Evaluation-and-Tuning.ipynb) | k-fold vs stratified k-fold, `cross_val_score` / `cross_validate`, `GridSearchCV`, `RandomizedSearchCV`, train-vs-CV overfitting curve |
| 8 | [08-Bayesian-Learning.ipynb](08-Bayesian-Learning.ipynb) | Normal–Inverse-Gamma conjugate update, prior → posterior, credible intervals, sequential updating, prior vs posterior predictive |
| 9 | [09-Deep-Generative-Models.ipynb](09-Deep-Generative-Models.ipynb) | DCGAN generator/discriminator, adversarial training loop on CIFAR-10, sample grids, loss curves, latent-space interpolation |
| 10 | [10-Model-Deployment-with-FastAPI.ipynb](10-Model-Deployment-with-FastAPI.ipynb) | FastAPI basics, Pydantic request validation, `/predict` endpoint, `TestClient`, background Uvicorn server over HTTP, joblib artefact |

---

## Running them

1. Open the notebook in Colab.
2. **Runtime → Run all.**
3. That's it.

Everything else is automatic:

* **Installations** are guarded — a package is installed only if it is missing. Colab already ships
  PyTorch, pandas, scikit-learn and matplotlib, so only `pyro-ppl`, `xgboost`, `hmmlearn`,
  `bayesian-optimization`, `fastapi`, `uvicorn`, `httpx` and `xlrd` may install, and each is small.
* **Datasets** are fetched from
  [`github.com/Piyush-linux/ML`](https://github.com/Piyush-linux/ML)
  (`customers-100.csv`, `titanic3.xls`, `enjoysport.xlsx`, `Churn_Modelling.csv`,
  `employee_promotion.csv`). If GitHub is unreachable, each notebook falls back to an equivalent
  synthetic table with the same schema so no cell breaks.
* **Scikit-learn built-in data** (Iris, breast cancer, California housing, CIFAR-10) is downloaded
  by the library itself.

### Notebook 9 needs patience (or a GPU)

`09-Deep-Generative-Models.ipynb` downloads CIFAR-10 (~170 MB) on the first run and then trains a
GAN for 2 epochs on an 8 000-image subset. On a free CPU runtime this takes several minutes. Switch
to **Runtime → Change runtime type → T4 GPU** to make it fast. The samples after 2 epochs are
coloured blobs — that is expected; raise `EPOCHS` to 20–50 for recognisable images.

### Notebook 10 and public URLs

Colab cannot expose port 8000 to the internet, so the notebook proves the API works by calling
`127.0.0.1:8000` from inside the same VM (a real Uvicorn server in a background thread). The last
markdown cell shows the optional `ngrok` / `cloudflared` route for a public URL.

---

## What was fixed relative to the original `.py` scripts

The source practicals were partly pseudo-code (prose headings, `Output:` blocks, `rough` notes) and
contained several bugs that made them fail on a clean machine. Each notebook is a faithful rewrite
with those fixed:

| Original issue | Fix |
|---|---|
| `def init(self)` instead of `__init__` in the GAN classes | correct constructor + `super().__init__()` |
| `randint` used without import | `from scipy.stats import randint` |
| `RandomizedSearchCV`, `cross_val_score` referenced but never imported | explicit imports |
| `df.fillna(method="ffill")` / `axis=` (removed in pandas 2/3) | `.ffill()` and explicit column handling |
| IQR capping took $Q_1$ from one phone column and $Q_3$ from the other | computed per column, then clipped |
| Learning-rate loop started from an empty list value | fixed schedule and working `lr` for the scratch gradient descent |
| GIF writer depended on an unavailable `ffmpeg` | replaced with an in-notebook sample grid |
| `pymc3` (unmaintained, broken on current Python) | replaced with Pyro SVI + an exact conjugate solution |
| `sns.kdeplot(..., shade=True)` (deprecated) | `fill=True` |
| `load_boston` (removed from scikit-learn 1.2) | mirror CSV → CMU fallback → synthetic fallback |
| `iris` used in the tuning practical but never loaded | `load_iris()` |
| Plot titles/axes labelled with the wrong variable | corrected labels |
| Printing a `csv.reader` object (Find-S trace) | converted to a `pandas.DataFrame` |

Every notebook was executed end-to-end on a clean environment before being committed.

---

## Requirements

All are pre-installed on Colab, or installed automatically by the notebook:

`numpy`, `pandas`, `matplotlib`, `seaborn`, `scipy`, `statsmodels`, `scikit-learn`,
`torch`, `torchvision`, `pyro-ppl`, `xgboost`, `bayesian-optimization`, `hmmlearn`,
`fastapi`, `uvicorn`, `httpx`, `joblib`, `openpyxl`, `xlrd`.
