# Experiment Design

## Conditions

| Group | Representation | Checks and rework |
| --- | --- | --- |
| G1 | SystemModel JSON IR followed by deterministic XLanguage generation | Schema validation, normalization, semantic checks, and bounded rework |
| G2 | SystemModel JSON IR followed by deterministic XLanguage generation | No explicit gate |
| G3 | Direct XLanguage generation | Static and structural-semantic checks with bounded rework |
| G4 | Direct XLanguage generation | No explicit gate |

G1 versus G2 and G3 versus G4 assess the contribution of checking and rework. G1 versus G3 compares representations with checks; G2 versus G4 compares representations without checks.

## Controls

- Models: Qwen Plus, DeepSeek Flash, Qwen Flash, and MiniMax.
- 18 tasks and five repetitions per task and condition; temperature 0.
- Identical upstream requirements, use cases, functional and subsystem analyses, architecture, and behavior artifacts for each task.
- Logical-model generation only; physical-model generation is excluded.
- At most three rounds of gate-guided rework for G1 and G3. G3 checks are matched to, or weaker than, the structural-semantic checks in G1.
- Compiler diagnostics and simulation traces are used only for final evaluation, never for repair.
- Memory, manual intervention, LLM semantic review, and injected scenario or event-recording components are disabled.

## Evaluation

The primary outcome is dynamic-change success:

```text
dynamic_pass = compile_pass AND (numeric_variable_changed OR state_machine_state_changed)
```

A simulator timeout does not invalidate a pass if a qualifying trace is already available. This criterion detects observable change. Compilation success is reported separately. Each model-condition result has 90 runs.

## Statistical comparisons

Task-level pass rates are calculated over five repetitions. Comparisons use exact, two-sided paired sign-flip permutation tests across 18 tasks. Holm adjustment is applied to the four comparisons within each model. For the cross-model comparison, rates are first averaged across models for each task, then tested with a separate Holm adjustment over the same four comparisons.

## Results

G1 has the highest dynamic-change pass rate for each evaluated model. Averaged across models, dynamic-change pass rates are 66.94% for G1, 5.00% for G2, 30.56% for G3, and 9.17% for G4. Counts and model-specific results are provided in the CSV tables.
