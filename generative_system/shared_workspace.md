# Shared Workspace

## Workspace structure

The workspace stores artifacts in the shared agent state under `files`, indexed by relative path.

| Directory | Artifacts |
| --- | --- |
| `requirement/` | Stakeholder needs, system context, and system requirements |
| `usecase/` | Use-case descriptions, JSON IR, and generated models |
| `analysis/` | Functional analysis and conceptual subsystem decomposition |
| `architecture/` | Logical and physical architecture, behavior descriptions, and JSON IR |
| `system/` | Generated logical models and component files |
| `physical/` | Generated physical models |
| `verification/` | Validation reports and simulation feedback |

## Sharing mechanism

- Subagents receive the shared file state with their assigned task and locate inputs by path or filename pattern.
- File tools read artifact contents, write text or JSON, and record edits. The edit tool appends an edit description and the replacement content to the artifact's stored history.
- Subagent file updates are returned to the parent agent and merged by path. Incoming entries replace matching entries; unrelated files are retained.
- Subsequent subagents reuse the merged artifacts as inputs. This connects requirements, analysis, architecture, model generation, and verification through explicit file dependencies.

## Read and write permissions

Each subagent declares `read_permissions` and `write_permissions` as lists of artifact directories. Read permissions identify its input scope; write permissions identify where it may create or update artifacts. An empty list grants no access of that type. Its configured toolset specifies the available file operations.

Representative configurations:

| Agent | Read directories | Write directories |
| --- | --- | --- |
| Logical architecture generation | `requirement`, `analysis`, `architecture` | `architecture` |
| Logical model generation | `architecture` | `architecture`, `system` |
| Physical model generation | `requirement`, `usecase`, `analysis`, `architecture`, `system`, `physical` | `architecture`, `physical`, `verification` |

