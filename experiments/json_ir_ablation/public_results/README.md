# Result Format

Rates are proportions from 0 to 1. Each model-condition combination contains 90 runs (18 tasks, five repetitions). Model labels are consistent across all tables; G1-G4 are defined in [Experiment Design](../experiment.md).

| File | Row unit | Columns |
| --- | --- | --- |
| `summary.csv` | Model and condition | `model`, `group`, `runs`, compilation and dynamic-change pass counts (`compile_pass`, `dynamic_pass`), and corresponding rates (`compile_rate`, `dynamic_rate`) |
| `task_rates.csv` | Task and model | `task_id`, `model`, and dynamic-change pass rates for `G1`, `G2`, `G3`, `G4` |
| `paired_tests.csv` | Model and paired comparison | `model`, `left_group`, `right_group`, `n_tasks`, `mean_difference` (left minus right), `p_value`, and `holm_p_value` |

`All models` denotes comparisons of task-level rates averaged across the four models. Rates and differences are rounded to six decimal places; p-values retain their source precision. Task descriptions are in [tasks.csv](../tasks/tasks.csv); scenario features are separated by semicolons.
