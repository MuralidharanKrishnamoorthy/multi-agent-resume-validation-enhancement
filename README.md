# Multi-Agent Resume Validation & Enhancement

A Python notebook that turns a text-based resume PDF into a revised Markdown resume and a summary of changes. It uses the OpenAI Agents SDK to coordinate a resume validator and an enhancer, with Pydantic models defining the output at each stage.

## Problem statement

A resume can list relevant skills without clearly showing where the candidate used them. The workflow separates evidence review from rewriting so the revision can improve how the experience is presented and flag keyword gaps that need verification.

## Key features

- Extracts text from a local PDF with `pypdf`.
- Reviews how the resume supports its listed skills and suggests improvements to wording, structure, and keywords.
- Prompts the enhancer to preserve factual details and return the complete revised resume in Markdown.
- Produces a JSON object containing the Markdown and a separate change summary.
- Wraps the run in an SDK trace named `Resume agent`.

## Technology stack and model configuration

| Component | Implementation |
| --- | --- |
| Runtime | Python 3.15, Jupyter with `ipykernel`, and `uv` |
| Orchestration | OpenAI Agents SDK with `Agent`, `Runner`, `as_tool()`, and `trace()` |
| Validator | `nvidia/nemotron-3-ultra-550b-a55b:free` |
| Enhancer | `nvidia/nemotron-3.5-super-vl:free` |
| Orchestrator | `gpt-6-luna` through the SDK's default OpenAI provider |
| Specialist model client | `AsyncOpenAI` configured for `https://openrouter.ai/api/v1`, wrapped by `OpenAIChatCompletionsModel` |
| Data and configuration | Pydantic, `pypdf`, and `python-dotenv` |

The model IDs are the notebook's configured values. Running the notebook requires access to those models and sufficient provider quota.

## Project architecture

![Architecture from PDF extraction through validator, orchestrator, enhancer, and final output](assets/architecture.png)

| Path | Purpose |
| --- | --- |
| `src/ai_agents/job_agent.ipynb` | Resume extraction, model and schema definitions, tool registration, and execution |
| `src/ai_agents/Profile.pdf` | Local input supplied by the person running the notebook |
| `assets/` | Architecture, execution workflow, and agent communication diagrams |
| `pyproject.toml`, `uv.lock`, `.python-version` | Dependency and Python version configuration |

### Agent responsibilities

| Agent | Responsibilities |
| --- | --- |
| Validator | Reviews the original resume, checks whether experience supports listed skills, and distinguishes supported keywords from gaps the candidate should verify. |
| Enhancer | Uses the original resume and validator findings to write a complete Markdown revision. Its prompt directs it to preserve roles, dates, qualifications, and contact information and to avoid inventing metrics, experience, skills, or credentials. |
| Orchestrator | Receives the extracted text, chooses and calls the specialist tools, passes the validator findings into the enhancer call, and returns the final result using the `Enhancer` schema. |

## Multi-agent execution workflow

![Sequential workflow showing the original resume and validator JSON entering the enhancer tool call](assets/workflow.png)

1. `Extract_text()` reads `Profile.pdf` and concatenates the extracted page text.
2. `Runner.run(orchestration, input=resume_text)` starts the orchestrator, whose instructions call for validation before enhancement.
3. The orchestrator invokes `validator_agent` with resume text. The validator produces a Pydantic `Validator` result, which the SDK exposes to the orchestrator as JSON tool output.
4. The orchestrator composes the input for `enhancer_agent` from the original resume in its run context and the validator findings returned in the tool result. The enhancer receives this information through its tool input. The notebook delegates sequencing and input composition to the orchestrator's prompt.
5. The enhancer returns a complete revision and change summary. The orchestrator returns a final `Enhancer` object, and the notebook prints it with `result.final_output.model_dump_json()`.

## Structured output and agents as tools

![The orchestrator invokes both specialists via as_tool and receives schema-backed tool results](assets/agent-communication.png)

| Pydantic schema | Field | Type and meaning |
| --- | --- | --- |
| `Validator` | `missing_keywords` | `list[str]` of keywords to consider |
| `Validator` | `reason` | `str` containing review findings and recommendations |
| `Enhancer` | `revised_resume` | Non-empty `str` containing the complete Markdown resume |
| `Enhancer` | `reason` | `str` summarizing the changes |

Both specialists declare their schemas with `output_type`. Calling `validator_agent.as_tool(tool_name="validator_agent", ...)` and `enhancer_agent.as_tool(tool_name="enhancer_agent", ...)` exposes them as callable tools. The orchestrator registers both tools and retains control of the parent run. [OpenAI Agents SDK tools documentation](https://openai.github.io/openai-agents-python/tools/)

## Installation and setup

Install `uv` and use a Jupyter-capable editor such as VS Code. From the checkout root, run:

```console
uv sync --locked
```

Select the project's `.venv` as the notebook kernel. The dependency lock specifies Python 3.15, and the default development dependencies include `ipykernel`.

### Environment variables

Create a local `.env` in the project root:

```dotenv
OPENROUTER_API_KEY=
OPENAI_API_KEY=
```

| Variable | Purpose |
| --- | --- |
| `OPENROUTER_API_KEY` | Authenticates the validator and enhancer. The notebook checks this value before initializing the specialist client. |
| `OPENAI_API_KEY` | Authenticates the orchestrator through the default SDK provider and is used by the default trace exporter. |

The notebook loads the dotenv file with `override=True`. Keep credentials and the local resume out of version control. [OpenAI Agents SDK configuration](https://openai.github.io/openai-agents-python/config/)

### Run the notebook

1. Put a text-based PDF named `Profile.pdf` in `src/ai_agents/`.
2. Open `src/ai_agents/job_agent.ipynb` and select the project kernel.
3. Use `src/ai_agents/` as the notebook working directory so the relative PDF path resolves. Run the cells in order.
4. Read the JSON printed by the final cell. The `revised_resume` value contains the Markdown document.

## Sample input and output

The following fictional example shows the data shapes. The notebook takes a PDF, whose extracted text in this example would contain:

```text
Jordan Lee
Support Engineer, Example Co. | 2023 to 2025
Used SQL to investigate customer-reported data issues.
```

Illustrative validator tool output:

```json
{
  "missing_keywords": ["SQL troubleshooting"],
  "reason": "The experience supports SQL troubleshooting. Make that relationship explicit in the experience bullet."
}
```

Illustrative final output:

```json
{
  "revised_resume": "# Jordan Lee\n\n## Experience\n**Support Engineer, Example Co.** | 2023 to 2025\n\n- Investigated customer-reported data issues using SQL.\n\n## Skills\n- SQL troubleshooting",
  "reason": "Rephrased the experience bullet and made the evidenced SQL skill explicit."
}
```

## Execution tracing and debugging

The final cell wraps the run in `trace("Resume agent")`. When trace export is enabled, open the OpenAI trace dashboard and inspect the agent and tool spans to confirm the call order and see what the orchestrator sent to the enhancer. Trace data may include resume content. For a run using personal data, set `OPENAI_AGENTS_TRACE_INCLUDE_SENSITIVE_DATA=0` or `OPENAI_AGENTS_DISABLE_TRACING=1` in the kernel environment before importing the SDK. [Trace dashboard](https://platform.openai.com/traces), [SDK tracing documentation](https://openai.github.io/openai-agents-python/tracing/)

| Symptom | What to check |
| --- | --- |
| PDF file error or empty text | Check the working directory and confirm the PDF has selectable text. |
| Authentication failure | Check which agent failed and verify the corresponding provider key. |
| Model or rate-limit error | Check access to the configured model and the corresponding provider's quota. |
| Missing findings in the rewrite | Inspect the validator output and enhancer input in the trace using a synthetic resume. |

## Future improvements

- Accept a configurable resume path and add OCR support for scanned PDFs.
- Pass typed validator results and original resume text explicitly if deterministic sequencing becomes a requirement.
- Add synthetic test cases covering unsupported claims, empty extraction, and provider failures.
- Accept an optional job description for role-specific review.
