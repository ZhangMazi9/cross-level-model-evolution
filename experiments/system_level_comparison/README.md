# System-Level Comparison

This benchmark compares the proposed multi-agent modeling method with a stage-wise direct generation baseline across 24 tasks. The baseline generates requirement, use-case, logical, and conceptual physical models through four sequential calls.

| Content | Description |
| --- | --- |
| [Tasks](tasks/rflp_benchmark_tasks.jsonl) | Task requirements and expected scenario features |
| [Baseline generation prompts](prompts/README.md) | Baseline configuration and complete prompt templates |
| [Evaluation](metrics/llm_scoring_protocol.md) | LLM evaluator configuration and scoring prompts |
| [Results](public_results/README.md) | Task-level check results, semantic-quality scores, and column definitions for both groups |

Each task record contains `task_id`, `domain`, `system_name`, `task_requirement`, and `expected_scenario_features`. Results use the same task identifiers.
