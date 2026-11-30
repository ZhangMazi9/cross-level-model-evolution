# Model Schemas and Conversion Rules

These files describe the logical and conceptual physical JSON intermediate representations and their deterministic conversion to XLanguage.

| Model | Machine-readable schema | Field and conversion reference |
| --- | --- | --- |
| Logical | [logical_model.schema.json](logical_model.schema.json) | [logical_model.md](logical_model.md) |
| Physical | [physical_model.schema.json](physical_model.schema.json) | [physical_model.md](physical_model.md) |

The JSON Schemas are exported directly from the implemented `SystemModel` and `PhysicalModel` definitions. They specify fields, types, enumerations, defaults, and declarative constraints. Python cross-field validators and semantic checks are documented separately because they are not fully represented in exported JSON Schema. Defaults are annotations; a generic JSON Schema validator does not insert them.

The documented tool path performs model validation and semantic checks before deterministic generation. The standard code-generation wrappers also require a semantic-review record with `status: "pass"`. Compilation and simulation are separate checks.
