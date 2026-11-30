# Paired-Seed Optimization

This experiment compares original-parameter initialization with concept-optimized initialization for landing-gear optimization across ten paired random seeds.

| File | Contents |
| --- | --- |
| [Threshold counts](threshold_counts.csv) | Ten seed pairs and the first evaluation count reaching each threshold |
| [Summary](summary.csv) | Reached-run counts and budget-capped evaluation statistics for each threshold and initialization |

## Experimental design

NSGA-II minimizes two acceleration measures: the positive peak and the magnitude of the negative peak. Threshold attainment is assessed using their sum, `F = max(zdd) + abs(min(zdd))`, in m/s². Lower values are better.

| Setting | Value |
| --- | --- |
| Seed pairs | 10, with two runs per seed |
| Population | 8 |
| Generations | 50 |
| Evaluation budget per run | 408: 8 initial candidates plus 50 × 8 offspring |
| Crossover | Simulated binary crossover; probability 0.9, distribution index 15 |
| Mutation | Polynomial mutation; per-variable probability 0.25, distribution index 20 |
| Initialization labels | `original`: original parameters; `concept`: concept-optimized parameters |

Within each pair, only the first initial candidate differs. The other seven candidates are identical and sampled uniformly within the parameter bounds. Both runs use the same seed-derived random plans for selection, crossover, and mutation. Seeds are retained as integer identifiers in `threshold_counts.csv`.

Evaluation counts include candidate evaluations within the paired optimization runs. The preceding concept optimization is excluded.

### Parameter bounds and initial candidates

| Parameter | Lower bound | Upper bound | Original | Concept-optimized |
| --- | ---: | ---: | ---: | ---: |
| `wheel_mass` | 240 | 430 | 300 | 429.8654379469 |
| `tire_stiffness` | 1300000 | 2000000 | 1700000 | 1300000.508463767 |
| `linear_damping_coeff` | 100 | 200 | 150 | 126.2259369480 |
| `quadratic_damping_gain` | 50 | 1600 | 100 | 1460.7465789418 |

## Results

Mean and median counts below use the budget-capped convention.

| Tolerance | Threshold (m/s²) | Original reached | Concept reached | Original mean / median | Concept mean / median |
| --- | ---: | ---: | ---: | ---: | ---: |
| 0.10% | 39.369147508 | 9/10 | 10/10 | 175.0 / 132.5 | 41.3 / 33.0 |
| 0.25% | 39.428142234 | 10/10 | 10/10 | 31.6 / 7.5 | 1.0 / 1.0 |
| 0.50% | 39.526466779 | 10/10 | 10/10 | 9.3 / 3.5 | 1.0 / 1.0 |

The concept-optimized initial candidate has a peak sum of `39.38055873277761 m/s²`, already below the 0.25% and 0.50% thresholds. It therefore reaches these thresholds on the first evaluation. At 0.10%, the original run in pair 1 does not reach the threshold within the budget.

## Column definitions

In `threshold_counts.csv`, `pair_id` is numbered 1–10, `seed` identifies the shared random seed, and the six count columns combine initialization with tolerance. For example, `original_evals_0_10_pct` is the first attainment count for original initialization at 0.10% tolerance. Empty values denote non-attainment.

In `summary.csv`, `tolerance_percent` uses percentage units (`0.1` means 0.10%). `threshold_peak_sum_m_s2` retains the numerical threshold. `hit_runs` and `total_runs` give attainment frequency. The four `*_budget_capped_evals` columns report mean, median, minimum, and maximum counts with non-attainment assigned `evaluation_budget`.
