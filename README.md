# Layer design for consensus steering and acceleration in multiplex networks

This repository contains the Python experiments and synthetic benchmark records accompanying Ruey-An Shiu's paper of the same title. No external dataset is required.

## Check the reported results

From the repository root, install the dependencies and regenerate the tables and figures from the supplied records:

~~~sh
python -m pip install -r numerical/requirements.txt
python numerical/make_tables.py
python numerical/plot_results.py
~~~

The generated LaTeX tables appear in `tables/` and the two vector figures appear in `figures/`. The primary per-design observations are in `numerical/paired_results.csv`. Match designs by network size, seed and coupling rule. The `steps` column counts individual averaging updates and the `seconds` column measures solver runtime. For the 20-vertex merged graphs, average `steps` separately for the isolated and coupled methods, then divide the difference by the isolated mean to obtain the relative reduction.

## Reproduce the numerical results

The recorded runs used Python 3.14.5 with the package versions in `numerical/requirements.txt`. In a fresh environment, run these commands from the project root.

```sh
cd numerical
python -m pip install -r requirements.txt
python merged.py
python switching.py
python multi_seed.py
python profile_check.py
python occupation_bound.py
python certificates.py
python steer_witness.py
python make_tables.py
python plot_results.py
```

| Script or output | What it reproduces |
|---|---|
| `instances.py`, `merged.py`, `switching.py` | Ring construction, matched isolated comparator, convex and local designs, and the fixed steering and 80-node examples |
| `multi_seed.py`, `paired_results.csv` | Three methods on 20 independent permutations at each of 20 and 40 vertices, evaluated under both coupling rules |
| `paired_summary.json`, `paired_weights.npz` | Graph-level means, standard deviations, paired bootstrap intervals, and optimized weights |
| `profile_check.py`, `profile_steps.csv` | Finite-time agreement for the same designs under 32 new initial profiles per graph |
| `occupation_bound.py`, `occupation_bound.json` | Budget-dependent stationary-flow outer intervals and the relaxed minimum steering budget |
| `certificates.py`, `certificate_checks.json` | Exact generalized-eigenvalue evaluation of the anchored rate certificate on saved candidates and its analytic upper bound |
| `steer_witness.py`, `steer_witness.json` | Rational dual multipliers for the switching lower bound, plus rational weights that certify the exact-target upper bound by continuity |
| `make_tables.py`, `plot_results.py` | The tables in `tables/` and figures in `figures/` |

NumPy's graph generator uses the seed argument plus the number of vertices. The main paired benchmark uses arguments 21000 through 21019. The fixed steering and larger examples use argument 18660. In the primary paired plot, improvements are isolated minus coupled. A positive spectral difference is a smaller per-update contraction factor and a positive time difference is an earlier crossing of the relative maximum-error threshold. Standard deviations describe variation across graphs. Confidence intervals use bootstrap resampling of entire paired graphs. In the held-out profile test, profile-level differences are averaged within graph before computing intervals.

The supplied numerical records are the ones used to typeset the paper. Runtime depends on hardware, and local optimization or nonunique LP optima can return different weights with other solver versions. Copy regenerated figures and tables to the accompanying LaTeX project to rebuild the article.

## Verify the new results

Run these commands from the project root in a Python 3 environment with NumPy installed.

```sh
python reproduce/check_structural_examples.py
python reproduce/verify_switching.py
python reproduce/verify_merged.py
```

The first script uses only the Python standard library. It checks the modular ring determinants, the rational six-node averaging matrices, the multipartite spectral factors and the two-cycle example. The other scripts use NumPy object arrays for exact rational operations. They check the lower and upper certificates for the switching cost and merged spectral factor without a numerical optimizer. Run with assertions enabled.
