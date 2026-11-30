# Baseline Prompts for Stage-Wise Direct Generation

This directory contains the prompt templates for the stage-wise direct-generation baseline in the system-level comparison. All prompt filenames use the `baseline_` prefix to identify this experimental group. The baseline uses a single agent with four sequential generation calls. Each stage receives a syntax reference, one complete example, the original task requirement, and the preceding model outputs.

## Configuration

| Parameter | Setting |
| --- | --- |
| Default model | Qwen Plus (selected through `XLANG_MODEL`) |
| Temperature | `0` |
| Generation calls | Four per task |
| Conversation | One shared conversation across all stages |
| Tool use during generation | None |
| Validation feedback and repair | None |

## Baseline Prompt Files

| Message | Template |
| --- | --- |
| System | [baseline_system_prompt.txt](baseline_system_prompt.txt) |
| Stage 1: Requirement model | [baseline_01_requirement_prompt.txt](baseline_01_requirement_prompt.txt) |
| Stage 2: Use-case model | [baseline_02_usecase_prompt.txt](baseline_02_usecase_prompt.txt) |
| Stage 3: Logical model | [baseline_03_logical_prompt.txt](baseline_03_logical_prompt.txt) |
| Stage 4: Conceptual physical model | [baseline_04_physical_prompt.txt](baseline_04_physical_prompt.txt) |

The templates include the complete syntax references and examples. No additional prompt assets are required for this baseline.

## Substitutions and message sequence

| Placeholder | Content |
| --- | --- |
| `{BASE_NAME}` | Model identifier prefix |
| `{TASK_REQUIREMENT}` | Original task requirement |
| `{REQUIREMENT_MODEL_TEXT}` | Stage 1 output |
| `{USECASE_MODEL_TEXT}` | Stage 2 output |
| `{LOGICAL_MODEL_TEXT}` | Stage 3 output |

Start with the system message. At each stage, append the instantiated template as a user message and the generated model text as an assistant message. Retain all preceding messages. If a response is enclosed in a Markdown code fence, use the extracted model text for the assistant message and subsequent substitutions.

For each preceding model inserted into a user template, retain the full text up to 50,000 characters. For longer models, concatenate the first 25,000 characters, `\n...[truncated]...\n`, and the last 25,000 characters. This rule applies only to the inserted copies; the assistant messages remain unchanged. The syntax references and examples are included in full.
