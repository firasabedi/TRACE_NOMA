# TRACE-NOMA: Certified Convex Deployment and Rate Control for RIS-Assisted NOMA Vehicular Downlinks

This repository contains the reference implementation and reproducibility package for the paper:

**Certified Convex Deployment and Rate Control for RIS-Assisted NOMA Vehicular Downlinks over Channel Knowledge Maps**  
Asaad S. Daghal and Firas Abedi  
*Physical Communication*, 2026

TRACE-NOMA is a field-based receding-horizon framework for RIS-assisted NOMA vehicular downlinks. Instead of relying on per-slot cascaded CSI and instantaneous rate optimization, it uses a channel knowledge map, beacon-derived vehicle kinematics, convex rate-domain synthesis, and dwell-feasible switching schedules.

---

## What is included

This repository includes:

- Reference implementation of TRACE-NOMA
- Shared RIS-NOMA vehicular simulator
- Seven-method benchmark suite
- Multi-RIS parallel-service experiment
- SIC-order crossover robustness experiment
- Control-plane overhead and latency model
- RIS-versus-DF-relay comparison
- Attribution ablation experiments
- Byzantine-beacon robustness experiment
- Trained SAC cross-validation
- Pre-generated data and manuscript figures
- Unit tests for correctness oracles

---

## Repository structure

```text
.
├── README.md
├── LICENSE
├── CITATION.cff
├── requirements.txt
├── pyproject.toml
├── run_all.sh
├── docs/
│   └── surrogate_parameters.md
├── trace_noma/
│   ├── config.py
│   ├── field.py
│   ├── kinematics.py
│   ├── ordering.py
│   ├── power.py
│   ├── rounding.py
│   ├── synthesis.py
│   ├── rh.py
│   ├── bench/
│   └── tests/
├── revision_experiments/
│   ├── multi_site_synthesis.py
│   ├── multi_site_sweep.py
│   ├── sic_crossover.py
│   ├── overhead_model.py
│   ├── df_relay_baseline.py
│   ├── attribution_ablations.py
│   ├── byzantine_beacon.py
│   ├── sac_env.py
│   ├── sac_train_and_validate.py
│   ├── drl_meta_check.py
│   └── rerun_seeds_50.py
└── results/
    ├── data/
    └── figures/
```

---

## Installation

Python 3.10 or newer is recommended.

```bash
python3 -m venv .venv
source .venv/bin/activate

pip install --upgrade pip
pip install -r requirements.txt
```

The default experiments run on CPU. No external dataset is required.

---

## Quick test

Run the correctness tests:

```bash
python -m pytest trace_noma/tests/ -q
```

Expected result:

```text
5 passed
```

---

## Reproduce the paper results

From the repository root:

```bash
bash run_all.sh
```

This runs the default reproduction path and regenerates the main numerical outputs and figures.

Optional longer runs:

```bash
RUN_SAC=1 bash run_all.sh
```

Runs the trained-SAC validation.

```bash
RUN_SEED_BUMP=1 bash run_all.sh
```

Reruns the 50-seed nominal benchmark.

```bash
RUN_ALL=1 bash run_all.sh
```

Runs all default and optional experiments.

---

## Main experiment scripts

| Manuscript item | Script |
|---|---|
| Multi-RIS synthesis oracle | `revision_experiments/multi_site_synthesis.py` |
| Multi-RIS capacity sweep | `revision_experiments/multi_site_sweep.py` |
| SIC crossover robustness | `revision_experiments/sic_crossover.py` |
| Signaling/storage overhead model | `revision_experiments/overhead_model.py` |
| RIS versus DF relay | `revision_experiments/df_relay_baseline.py` |
| Attribution ablations | `revision_experiments/attribution_ablations.py` |
| Byzantine-beacon robustness | `revision_experiments/byzantine_beacon.py` |
| Trained SAC validation | `revision_experiments/sac_train_and_validate.py` |
| DRL ranking meta-check | `revision_experiments/drl_meta_check.py` |
| 50-seed nominal benchmark | `revision_experiments/rerun_seeds_50.py` |

You can run any script individually, for example:

```bash
python -m revision_experiments.overhead_model
python -m revision_experiments.sic_crossover
python -m revision_experiments.df_relay_baseline
```

---

## Outputs

Generated outputs are written to:

```text
results/data/
results/figures/
```

The repository already includes pre-generated outputs for convenience.

---

## Notes on comparison methods

The benchmark uses a common simulator so that all methods share the same geometry, mobility, channel model, deadlines, and random seeds.

The methods named PRIME-NOMA-SAC, BD-RIS-AO, and TD3-STAR are benchmark implementations of the corresponding algorithm classes inside this shared simulator. They are not claimed to reproduce private training pipelines or exact numerical results from the original authors’ codebases.

The complete parameter list is provided in:

```text
docs/surrogate_parameters.md
```

---

## Citation

If you use this code, please cite the associated paper:

```bibtex
@article{daghal2026tracenoma,
  title   = {Certified Convex Deployment and Rate Control for RIS-Assisted NOMA Vehicular Downlinks over Channel Knowledge Maps},
  author  = {Daghal, Asaad S. and Abedi, Firas},
  journal = {Physical Communication},
  year    = {2026}
}
```


-Corresponding author: **Firas Abedi**  
Email: `firasabedi@atu.edu.iq`
