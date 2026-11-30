# System-Level Comparison Results

| File | Contents |
| --- | --- |
| [checks_baseline.csv](checks_baseline.csv) | Task-level check results for the stage-wise direct-generation baseline |
| [checks_method.csv](checks_method.csv) | Task-level check results for the proposed method |
| [scores_baseline.xlsx](scores_baseline.xlsx) | Semantic-quality scores for the baseline |
| [scores_method.xlsx](scores_method.xlsx) | Semantic-quality scores for the proposed method |

## Check Results

Each CSV contains 24 rows, one per task. `task_id` matches the benchmark task identifier; `task_description` contains the task description. The four check columns record requirements/use-case syntax checking, logical-model compilation, physical-model compilation, and the combined result. Values are binary: `1` means pass and `0` means fail. `All Checks Pass Count` is `1` only when all three checks pass.

## Semantic Scores

Each workbook row records one criterion score for one task in one evaluation repetition.

| Column | Description |
| --- | --- |
| `task_id` | Benchmark task identifier |
| `item_id` | Anonymous evaluation-item identifier |
| `repeat` | Evaluation repetition (1–3) |
| `criterion` | Evaluation criterion |
| `score` | Integer rating from 1 to 5; higher is better |

Each file contains 360 records: 24 tasks × 3 repetitions × 5 criteria. The criteria cover logical architecture, physical architecture, logical simulation meaningfulness, physical simulation meaningfulness, and logical–physical consistency.
