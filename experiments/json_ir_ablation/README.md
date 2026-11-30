# JSON IR Ablation

This experiment compares JSON intermediate representation (JSON IR) with direct XLanguage generation, with and without static checks and bounded rework.

The design includes 18 tasks, four conditions, five repetitions, and four language models: 360 runs per model and 1,440 runs in total.

| File | Contents |
| --- | --- |
| [Experiment](experiment.md) | Conditions, controls, and evaluation criteria |
| [Tasks](tasks/tasks.csv) | Task requirements and expected scenario features |
| [Summary](public_results/summary.csv) | Compilation and dynamic-change results by model and condition |
| [Task rates](public_results/task_rates.csv) | Dynamic-change pass rates for each task and model |
| [Paired tests](public_results/paired_tests.csv) | Paired comparisons with multiplicity adjustment |
| [Result format](public_results/README.md) | Column definitions |
