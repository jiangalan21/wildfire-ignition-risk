# Where Do Wildfires Start? Bayesian Networks for Daily Ignition Risk in San Diego County

A CSE 150A (UC San Diego, Fall 2026) team project that predicts the daily chance of a wildfire starting in each one-square-mile cell of San Diego County, using weather, terrain, vegetation and the cell's own fire history.

**[Project page](https://jiangalan21.github.io/wildfire-ignition-risk/)** · **[Full report (PDF)](report/report.pdf)**

## Results

- Built a **17-million-row cell-day table** from ten years of ignition records (2015–2024), joined to gridded weather (gridMET), elevation (USGS) and vegetation (LANDFIRE) data.
- Compared **eight discrete Bayesian network structures**: hand-built, data-learned (BIC hill climbing) and latent-variable (EM).
- On the held-out years 2023–2024 (3.4 million cell-days, 535 fires), the **hill-climbing structure performed best (ROC-AUC 0.829)**.
- Recent fire history is by far the strongest signal. Temperature adds some information, while humidity, wind and vegetation add little once those are known.

![Learned hill-climbing network](report/figures/dag_hillclimb.png)

## My role

I designed the experimental network structures (models E–H): the fuel-structure DAG, an expert DAG without weather, a fuel-and-burn-history-only DAG, and the greedy BIC hill-climbing search that learned the best-performing structure. I also added the generalization and hill-climbing stability analyses (`generalization.py`, `hillclimb_stability.py`), which check that the learned structure holds up across training splits and parent limits.

Team: Dzaiddin Khazani, Natalin Duangpanya, Alan Jiang, Richard Zamfir, Destin Tanjuaquio. Each person's contributions are listed in the report.

## Repository

| Path | What it is |
|---|---|
| `report/` | Final report (PDF + LaTeX source) and figures |
| `bn.py` | Bayesian network: CPT fitting from weighted counts, exact inference by variable elimination |
| `define_structures.py`, `structure_search.py` | Network structures A–H and the BIC hill-climbing search |
| `fit_models.py`, `fit_latent.py`, `evaluate.py` | Parameter learning, the latent EM model, test-set metrics with bootstrap CIs |
| `generalization.py`, `hillclimb_stability.py`, `independence_tests.py` | Robustness and independence analyses |
| `results/` | Metrics tables, figures and analysis write-ups |
| `PIPELINE.md` | How to run each step |

The raw data (about 7 GB of rasters and the FPA-FOD SQLite database) is not included. See the report's data section for the public sources.
