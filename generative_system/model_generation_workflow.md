# XLanguage Model Generation Workflow

The system transforms a natural-language requirement into requirement, use-case, logical, and conceptual physical models. The complete workflow comprises thirteen stages, with JSON IR generation, deterministic XLanguage conversion, validation, and bounded repair.

## Execution and orchestration

A dedicated main agent coordinates Steps 1–8 through specialized subagents. Each assignment includes the original requirement, system domain, shared model identifier, and input and output specifications. The agent checks stage outputs and stops after the behavior specification. The pipeline then invokes Steps 9–13 in dependency order.

The general orchestrator also exposes Steps 9–13 through dedicated stage tools. Each tool executes its stage's internal generation and validation procedure.

## Complete stage sequence

| Step | Agent or stage tool | Responsibility | Main artifacts |
| --- | --- | --- | --- |
| 1 | `stakeholder_needs_agent` | Extract stakeholder needs | Stakeholder needs document |
| 2 | `system_context_agent` | Define system boundaries and context | System context document |
| 3 | `use_cases_json_ir_agent` | Generate use-case IR and XLanguage | Use-case JSON IR and XLanguage model |
| 4 | `functional_analysis_agent` | Decompose system functions | Functional analysis |
| 5 | `concept_subsystems_agent` | Identify conceptual subsystems | Conceptual subsystem decomposition |
| 6 | `system_requirements_json_ir_agent` | Generate requirement IR and ReqXL | Requirement JSON IR and ReqXL model |
| 7 | `logical_architecture_agent` | Define logical structure and interfaces | Logical architecture specification |
| 8 | `subsystem_behavior_agent` | Specify states, transitions, and interactions | Subsystem behavior specification |
| 9 | `step9_logical_model_agent` | Generate and validate the logical model | Logical JSON IR, system and subsystem XLanguage models, evidence, and diagnostics |
| 10 | `step10_physical_mapping_agent` | Map logical roles and signals to physical entities | Logical–physical mapping and physical modeling context |
| 11 | `step11_physical_architecture_agent` | Define physical components and interfaces | Physical architecture specification |
| 12 | `step12_physical_behavior_agent` | Specify physical dynamics and algebraic behavior | Physical behavior JSON specification |
| 13 | `step13_physical_model_agent` | Generate and validate the physical model | Physical JSON IR, XLanguage model, simulation evidence, and diagnostics |

```mermaid
flowchart TD
  A["User requirement"] --> B["1–2. Needs and context"]
  B --> C["3. Use-case model"]
  C --> D["4–5. Functions and conceptual subsystems"]
  D --> E["6. Requirement model"]
  E --> F["7–8. Logical architecture and behavior"]
  F --> G["9. Logical model generation and validation"]
  G --> H["10. Physical context and logical–physical mapping"]
  H --> I["11. Physical architecture"]
  I --> J["12. Physical behavior"]
  J --> K["13. Physical model generation and validation"]
```

Verification and simulation are incorporated into Steps 9 and 13. Their results accompany the generated logical and physical models.

## Upstream artifact completion

Steps 1–8 share artifacts through the agent workspace. Requirement and use-case subagents use their JSON IR generators and validation tools. Before Step 9, the pipeline checks that all required artifacts belong to the same model, text artifacts are nonempty, and JSON artifacts contain nonempty objects.

Missing or invalid outputs trigger a targeted completion request in the same agent thread and workspace. The request identifies the affected stages, exact paths, and reusable artifacts. If the completion budget is exhausted, the upstream stage fails and retains its outputs and diagnostics.

## Logical model generation

Step 9 uses `SystemModel` and the source artifacts from Steps 1–8:

1. Generate logical JSON IR directly from the requirements, architecture, and behavior specifications.
2. Check container structure, normalize supported low-risk representations, and validate schema, declarations, connections, and required scenario coverage.
3. Check signal sources, condition-dependent behavior, and requirement-supported timing constraints; perform LLM semantic review against the source artifacts.
4. Convert accepted IR into XLanguage through deterministic generation and validate the generated syntax.
5. Compile and run the model through XCom, then record CSV, activity, and scenario-reference diagnostics.

## Logical-to-physical transformation

Step 10 reads the upstream requirements and behavior specification, selected logical IR, logical evidence package, and validation summary. It generates a mapping of logical roles, information flows, controlled quantities, physical entities, signals, boundaries, feedback paths, and evaluation metrics. A companion context file records the evidence needed for physical modeling.

Step 11 uses this mapping and context to define components, ports, connections, sources, boundaries, and observable quantities. Step 12 adds parameters, state variables, initial equations, differential or algebraic relations, assumptions, and simulation intent.

These stages use controlled LLM calls with fixed artifact dependencies. Their combined outputs undergo required-file, JSON-object, nonempty-text, and minimum-content checks. Physical measurements and responses follow the modeled plant and requirements; logical test measurements are not imposed as physical response trajectories.

## Physical model generation

Step 13 reads the logical evidence package and the context, mapping, architecture, and behavior artifacts from Steps 10–12:

1. Generate `PhysicalModel` JSON IR.
2. Apply supported normalization, schema validation, physical semantic checks, and LLM semantic review.
3. Generate XLanguage deterministically and validate its syntax.
4. Compile and run the model through XCom.
5. Inspect CSV outputs and check traceability between the logical evidence, mapping, physical components, signals, and observable results.

Physical consistency checks use the actual logical model and its source requirements.

