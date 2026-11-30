# Logical Model Schema and Conversion

Root object: `SystemModel`. Complete field definitions are provided in [logical_model.schema.json](logical_model.schema.json).

## Structure

| Object | Required fields | Other fields |
| --- | --- | --- |
| `SystemModel` | `name` | `simulation_stop_time`, `subsystems`, `connections`, `scenario_witnesses` |
| `Assignment` | `variable`, `value` | None |
| `Connection` | `from_subsystem`, `from_port`, `to_subsystem`, `to_port` | None |
| `OutputAction` | `port`, `value` | None |
| `Parameter` | `name`, `value` | None |
| `Port` | `direction`, `data_type`, `name` | `signal_kind`, `unit`, `required_usage` |
| `ScenarioWitness` | `requirement_id`, `source_subsystem`, `source_port`, `target_subsystem`, `target_port`, `response_subsystem`, `response_state` | None |
| `State` | `name` | `is_initial`, `entry_hold_time`, `transitions` |
| `SubSystem` | `name` | `role`, `boundary_mode`, `parameters`, `variables`, `ports`, `states` |
| `TimingRequirement` | `source_file`, `quote` | None |
| `Transition` | `trigger_type`, `target_state` | `behavior_rule_id`, `trigger_value`, `condition`, `priority`, `assignments`, `outputs`, `post_assignments`, `timing_requirement` |
| `Variable` | `name`, `data_type`, `initial_value` | None |

## Constraints

- Undeclared properties are rejected at every object level. Numeric fields do not accept non-finite values.
- Port types are `real` or `bool`; mutable variable types are `real`, `bool`, or `int`. Variable names match `^[A-Za-z_][A-Za-z0-9_]*$`. A Python validator requires each initial value to match its declared variable type.
- Subsystem roles are `business`, `external_source`, or `observer`. Boundary modes are `stimulus` or `passive` when supplied. These classifications guide checks and are not separate XLanguage declarations.
- Triggers are `receive` or `timeover`. `priority`, when supplied, is a nonnegative integer. State hold durations are nonnegative; an explicit simulation horizon must be positive.
- Collections default to empty arrays. The root schema alone permits an empty subsystem list; generation rejects it. Semantic checks additionally cover unique declarations, initial-state selection, declared references, compatible connections, expression types, branch ordering, variable assignments, and event-source availability.
- Assignment targets must be mutable variables. Guards observe the values before the selected branch's assignments. Assignment lists execute in order; output actions precede `post_assignments`.
- `signal_kind`, `unit`, `required_usage`, `behavior_rule_id`, `timing_requirement`, and `scenario_witnesses` carry semantic or traceability information. Scenario obligations depend on the task's source context and are not established by the standalone JSON Schema.

## Normalization and checking

Before structural validation, the code-generation tool performs limited normalization: `type` may become `data_type` for ports; supported endpoint aliases become explicit connection fields; recognized output-action strings become `{port, value}` objects; numeric 0/1 outputs on Boolean ports become Boolean values; and Boolean expressions are normalized. A `timeover` trigger value is cleared because the state hold duration controls scheduling.

The normalizer does not invent missing business ports, delete invalid connections, or silently remove duplicate subsystems. Missing explicit durations on timeout states produce diagnostics. High-risk diagnostics with medium or high severity block generation and require IR correction. The standard wrapper also requires a passing semantic-review record. Optional simulation-harness injection is disabled by default.

## JSON IR to XLanguage mapping

| JSON IR element | Generated XLanguage |
| --- | --- |
| `SystemModel.name` | Package name; the assembly type is `<name>System` |
| `subsystems[i].name` | `discrete <name> ... end;` |
| `parameters` | `parameter:` entries: `real <name> = <value>;` |
| `ports` | `port:` entries: `event <direction> <data_type> <name>;` |
| `variables` | `value:` entries with declared type and initial value |
| `states[].is_initial` | `initial state <name>` when true; otherwise `state <name>` |
| `states[].entry_hold_time` | `when entry then statehold(<duration>); end;` |
| `trigger_type: receive` | `when receive(<trigger_value>) then ... end;` |
| `trigger_type: timeover` | `when timeout then ... end;` |
| `condition` and `priority` | Ordered guarded branches within a shared trigger handler |
| `assignments` | `<variable> = <expression>;` before outputs |
| `outputs` | `send(<port>, <value>);` |
| `post_assignments` | Assignments after outputs |
| `target_state` | `transition(<target_state>);` |
| `connections` | Assembly `connect(<source_instance>.<port>, <target_instance>.<port>);` |
| `simulation_stop_time` | `solver StopTime = <value>;`; the generator default is 10.0 if omitted |

The emitted transition order is guard selection, assignments, outputs, post-assignments, and state transition. Branches sharing a trigger use declared order unless priorities are supplied; priorities must then be complete and unique, with smaller values first. An unconditional or constant-true fallback must be last. `behavior_rule_id` does not change execution order.

A zero or null hold duration produces `statehold(0.0)` for a state with timeout transitions and `statehold(infinite)` otherwise. A positive duration is emitted as supplied. Semantic checks may reject an input before this rendering step.

Boolean values become `true` or `false`; expression strings remain executable expressions rather than quoted strings. Boolean operators are normalized to XLanguage spelling. Instance names are derived deterministically from subsystem names, with suffixes for collisions. Duplicate or case-colliding subsystem names are rejected.

## Generated artifacts

- `system/subsystems/<subsystem>.xl`: individual discrete component definitions.
- `system/<name>.xl`: package containing components, assembly connections, a `pruning` instance named `sys`, and the simulation block.
- `system/system_code.xl`: a copy of the package output.

The package and its copy are omitted when `skip_couple` is true, or when there is at most one subsystem and no connections. In that case, only component files are returned. The wrapper retains raw IR, normalized IR, and diagnostic JSON alongside the model input.

This document describes the model schema and generation interface.
