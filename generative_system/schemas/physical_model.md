# Physical Model Schema and Conversion

Root object: `PhysicalModel`. Complete field definitions are provided in [physical_model.schema.json](physical_model.schema.json).

## Structure

| Object | Required fields | Other fields |
| --- | --- | --- |
| `PhysicalModel` | `package_name`, `couple` | `components`, `pruning`, `simulation` |
| `PhysicalComponent` | `name`, `kind` | `description`, `parameters`, `values`, `ports`, `initial_equations`, `equations`, `actions` |
| `PhysicalConnection` | `from_instance`, `from_port`, `to_instance`, `to_port` | None |
| `PhysicalCouple` | `name` | `parts`, `connections` |
| `PhysicalParameter` | `name`, `value` | `data_type`, `dimensions`, `description` |
| `PhysicalPart` | `component`, `instance` | None |
| `PhysicalPort` | `direction`, `name` | `data_type`, `description` |
| `PhysicalPruning` | `couple_name` | `instance_name` |
| `PhysicalSimulation` | None | `model_name`, `run_instance`, `stop_time`, `solver_options` |
| `PhysicalValue` | `name` | `data_type`, `initial`, `dimensions`, `description` |

## Constraints

- Components are `continuous` or `block`. A Python validator requires at least one equation for a continuous component and at least one action for a block.
- Port directions are `input` or `output`. Declaration types are `int`, `real`, `bool`, or `string`, with `real` as the default.
- The `value` and `initial` fields are defined as numeric scalars, numeric vectors, or numeric matrices. Their schema does not become a Boolean or string schema when `data_type` changes.
- A Python validator requires at least one component. Every part must reference a defined component; connection instances and ports must exist; connections must run from output to input with matching data types. If pruning is supplied, its couple name must match the assembly name.
- Extra fields follow the Pydantic default of being ignored during model construction. The exported schema does not forbid them. Additional metadata should not be assumed to survive conversion.
- `pruning` and `simulation` are structurally optional. The semantic checker requires pruning when simulation is present, a positive stop value when supplied, and a nonempty assembly. The converter does not synthesize omitted pruning or simulation blocks.

## Semantic checks

The physical semantic checker examines continuous dynamics, declared derivative states and their initial equations, symbol declarations, reserved names, interface connectivity, and physical-component identity. It also diagnoses isolated components and unsupported expressions. Diagnostics with high risk and medium or high severity block the standard conversion wrapper. A passing semantic-review record is also required.

The generator can normalize statement syntax, including supported conditional forms, but this does not guarantee acceptance by the wrapper. For example, the semantic checker rejects statement-level conditionals in the checked equation/action lists and calls to `min()` or `max()`. Generated syntax, semantic acceptance, and compiler acceptance are separate checks.

## JSON IR to XLanguage mapping

| JSON IR element | Generated XLanguage |
| --- | --- |
| `package_name` | `package <name> ... end;` |
| `components[].kind` and `name` | `continuous <name>` or `block <name>` |
| `parameters` | `parameter:` entries with declared type, dimensions, and value |
| `values` | `value:` entries; initialization is emitted only when `initial` is supplied |
| `ports` | `port:` entries: `<direction> <data_type> <name>;` |
| `initial_equations` | `initial equation:` statements |
| `equations` for `continuous` | `equation:` statements |
| `actions` for `block` | `action:` statements |
| `couple.name` | `couple <name> ... end;` |
| `couple.parts` | `part:` entries: `<component> <instance>;` |
| `couple.connections` | `connect(<from_instance>.<from_port>, <to_instance>.<to_port>);` |
| `pruning` | `pruning: instance <instance_name> of <couple_name> {} end;` |
| `simulation.model_name` | `simulation of <model_name> { ... }`, defaulting to the package name |
| `simulation.run_instance` | `run instance <name>;`, defaulting to `sys` |
| `simulation.stop_time` | `solver StopTime = <value>;` when supplied |
| `simulation.solver_options` | One `solver <key> = <value>;` statement per entry |

Declaration identifiers are sanitized to ASCII letters, digits, and underscores; repeated underscores are collapsed and a leading digit is prefixed with an underscore. Expressions are not globally renamed, so inputs should already use valid, consistent identifiers.

Numeric vectors use `[a, b]`; matrix rows are separated by semicolons. Array dimensions follow the declaration name, such as `real table[2, 2]`. Literal Boolean values use lowercase spelling, and string literals are quoted when handled by the scalar formatter. Descriptions are not emitted as executable statements.

Statements are trimmed, `&&` and `||` are normalized to `and` and `or`, and terminating semicolons are supplied where appropriate. The generator can rewrite `y = if condition then a else b` into a statement-level conditional. It renders supplied equations and actions.

Only `equations` are emitted for continuous behavior and only `actions` for block behavior. An irrelevant behavior list is not converted into the other form.

## Generated artifacts

`physical/<package_name>.xl` contains the component definitions and assembly, followed by pruning and simulation sections when supplied. The conversion wrapper also retains raw IR, the model-dumped IR, and diagnostics. The model-dumped representation includes parsed defaults and excludes ignored extra fields.

This document describes the model schema and generation interface.
