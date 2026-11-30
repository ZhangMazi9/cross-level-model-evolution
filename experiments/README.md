# Experiments

These experiments evaluate the modeling workflow, the contribution of JSON intermediate representation (IR), and paired-seed optimization.

| Experiment | Contents |
| --- | --- |
| [System-level comparison](system_level_comparison/README.md) | Proposed method versus stage-wise direct generation across 24 tasks; task definitions, generation prompts, LLM scoring configuration, and score tables |
| [JSON IR ablation](json_ir_ablation/README.md) | JSON IR versus direct XLanguage generation, with and without static checks and bounded rework; 18 tasks, four conditions, four models, and CSV results |
| [Paired-seed optimization](paired_seed_optimization/README.md) | Original-parameter versus concept-optimized initialization across ten paired random seeds |
