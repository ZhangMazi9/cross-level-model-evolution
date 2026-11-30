# LLM Evaluation Configuration and Prompts

## Configuration

| Parameter | Setting |
| --- | --- |
| Evaluator | DeepSeek Flash |
| API | OpenAI-compatible Chat Completions |
| Environment variables | `QWEN_BASE_URL`, `QWEN_API_KEY` |
| Temperature | `0` |
| Repetitions | Three independent requests per model pair |
| Maximum attempts | Three per request, including the initial attempt |
| SDK automatic retries | Disabled (`max_retries=0`) |
| Concurrent requests | 8 |
| Response format | JSON requested through the prompt; no API-level `response_format` parameter |

## System Prompt

```text
You are an independent evaluator of system models written in X language (an MBSE modeling and simulation language). You evaluate one logical model and one conceptual physical model against the original task requirement. You do not know which method produced the models. Return only one JSON object.
```

## User Prompt

```text
Evaluate the two models below using the rubric. Use integers from 1 to 5. Use the anchor descriptions to choose the level; levels 2 and 4 lie between the neighboring anchors.
Judge only the content of the model texts. Do not reward length, comments, or naming style. Do not assume that a model compiles or runs. For the two simulation criteria, judge the scenarios, events, and equations specified in the model text.
For each criterion, give the score and one or two sentences of evidence that name concrete model elements (subsystems, ports, states, variables, equations, events).

These are identical to manuscript Table 4 and must not be reworded.

Key | Criterion | Evaluated model | Assessment question
logical_architecture_reasonableness | Logical architecture soundness | Logical model | Are the subsystem decomposition, ports, states, transitions, and connections appropriate for the task requirement?
physical_architecture_reasonableness | Physical architecture soundness | Conceptual physical model | Are the physical components, system boundary, sensors, actuators, controllers or evaluators, and interfaces appropriate and traceable?
logical_simulation_meaningfulness | Logical simulation meaningfulness | Logical model | Do the specified events, mode changes, and state transitions reflect the scenarios of the task requirement instead of placeholder behavior?
physical_simulation_meaningfulness | Physical simulation meaningfulness | Conceptual physical model | Do the variables, equations, disturbances, boundary conditions, and response directions have plausible physical meaning?
logical_physical_consistency | Logical-physical consistency | Both models | Does the physical model refine the logical model with consistent subsystem-to-component mapping, interfaces and signals, event scenarios, control objectives, monitored quantities, and simulation variables?

The two simulation criteria judge the scenarios, events, and equations specified in the model text.
The evaluator receives no compilation or simulation results.

Score anchors

Levels 1, 3, and 5 keep the meaning of the original anchors (poor / acceptable but flawed / excellent).

Logical architecture soundness
- 5: Every function required by the task is assigned to a subsystem with a clear responsibility; ports, states, transitions, and connections are complete and mutually consistent; no dangling ports, unreachable states, or contradictory transitions.
- 4: All required functions are covered; at most minor defects (a redundant element, one missing non-critical port or transition) that do not affect the main control logic.
- 3: The main subsystems exist, but at least one required function has no responsible subsystem, or several connections or transitions are missing or inconsistent; usable only after correction.
- 2: The decomposition reflects the requirement only partially; major functions are missing or incoherently merged; many dangling or inconsistent elements.
- 1: No meaningful decomposition, unrelated to the requirement, or empty/placeholder content.

Physical architecture soundness
- 5: The physical components, system boundary, sensors, actuators, and controllers or evaluators needed by the requirement are all present; interfaces are explicit and each component can be traced to a requirement or logical function.
- 4: All essential components are present and traceable; minor gaps (one missing sensor or interface of secondary importance).
- 3: Essential components exist, but at least one required sensor, actuator, or controller is missing, or the system boundary or interfaces are unclear for several components.
- 2: Only part of the physical system is represented; several essential components or interfaces are missing; traceability is largely absent.
- 1: No recognizable physical architecture for the task, or empty/placeholder content.

Logical simulation meaningfulness
- 5: The model specifies events, mode changes, and state transitions for every scenario named in the requirement (normal operation, commanded changes, disturbances, abnormal or protective conditions), with triggering conditions that follow from the requirement.
- 4: All main scenarios are specified; one secondary scenario or trigger condition is missing or simplified.
- 3: Some required scenarios are specified, but at least one main scenario (for example the abnormal or disturbance case) is missing, or triggers are arbitrary timings unrelated to system conditions.
- 2: Only a nominal sequence is specified; most required scenarios are absent.
- 1: No meaningful events or transitions, or purely formal placeholder behavior.

Physical simulation meaningfulness
- 5: State variables, equations, parameters, disturbances, and boundary conditions are physically plausible for the task; units and magnitudes are consistent; responses to inputs and disturbances have the correct direction.
- 4: Physically plausible overall; minor issues (one questionable parameter value or simplified equation) without wrong response directions.
- 3: The main dynamics are present, but there are clear physical errors (implausible magnitudes, missing conservation terms, a wrong sign in a secondary path) or important disturbances are not modeled.
- 2: The dynamics are largely implausible, mostly algebraic placeholders, or contain wrong response directions in main paths.
- 1: No meaningful physical behavior, or empty/placeholder equations.

Logical-physical consistency
- 5: Every logical subsystem maps to identifiable physical components; interfaces and signals, event scenarios, control objectives, monitored quantities, and simulation variables correspond without contradiction.
- 4: The mapping is complete for the main subsystems; minor naming or signal mismatches that do not change meaning.
- 3: The mapping holds for some subsystems, but at least one logical subsystem, key signal, or scenario has no physical counterpart, or a control objective differs between the models.
- 2: Only a few correspondences exist; the two models describe largely different structures or scenarios.
- 1: No recognizable correspondence between the logical and physical models.

Return exactly this JSON structure:
{"logical_architecture_reasonableness": {"score": <int>, "evidence": "<text>"},
 "physical_architecture_reasonableness": {"score": <int>, "evidence": "<text>"},
 "logical_simulation_meaningfulness": {"score": <int>, "evidence": "<text>"},
 "physical_simulation_meaningfulness": {"score": <int>, "evidence": "<text>"},
 "logical_physical_consistency": {"score": <int>, "evidence": "<text>"}}

=== Original task requirement ===
{TASK_REQUIREMENT}

=== Logical model ===
{LOGICAL_MODEL_TEXT}

=== Conceptual physical model ===
{PHYSICAL_MODEL_TEXT}
```
