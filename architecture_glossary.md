# Modern AI architecture: a practical glossary and QA map

Original synthesis, not a reproduction of the linked sources. See the index for research and official guides.

| Term | Meaning | What to test |
|---|---|---|
| Agent harness | Runtime surrounding the model: loop, tools, context, state, permissions, retries and observability. | Task recovery, time limits, permissions, tool errors, state integrity. |
| Evaluation harness | Separate machinery to run tests, reset fixtures, grade outputs and collect traces. | Reproducibility, judge calibration, isolation, reporting. |
| Harness engineering | Designing and improving the execution environment and feedback loops for agents. | Regression after changes to tools, models, or prompts. |
| Context engineering | Selecting, ordering, compressing and isolating the information sent to the model. | Stale context, truncation, conflicting facts, retrieval relevance. |
| Prompt engineering | Designing the instructions given to the model. | Instruction adherence, ambiguity, conflicts. |
| Agent loop | Observe state, choose action, execute, inspect result, repeat or stop. | Termination, retries, duplicate side effects. |
| Workflow | Predetermined or bounded execution path. | Branching, error propagation, rollback. |
| Orchestrator | Coordinates workers, tools, or models. | Handoffs, concurrency, timeout and partial failure. |
| Router | Chooses a specialized model, capability or tool. | Misrouting, fallbacks, latency. |
| Planner-executor | Separates task decomposition from execution. | Plan correctness, drift, replanning. |
| Evaluator-optimizer | Generates a result, checks it and revises within a budget. | Convergence, judge bias, stopping conditions. |
| ReAct | Interleaving reasoning and environmental actions. | Grounding on observations, invalid tool use. |
| Human in the loop | Approval or intervention for selected actions. | No action before required approval. |
| MCP | Protocol for connecting applications to tools, resources and prompts. | Authorization, schema validation, untrusted tool output. |
| A2A | Protocol for interoperability between agents. | Identity, delegation, state synchronization. |
| RAG | Retrieval of external evidence for generation. | Recall, faithfulness, citation quality and access control. |
| Episodic memory | Records of prior events or interactions. | Cross-session recall, event order, isolation. |
| Semantic memory | Durable facts or preferences. | Updates, contradictions, relevance, deletion. |
| Procedural memory | Reusable workflows or skills. | Correct selection, versioning, unsafe instructions. |
| Memory lifecycle | Write, consolidate, retrieve, update, forget. | Unauthorized persistence, stale facts and deletion. |
| Agent skill | Reusable capability package, often instructions plus resources. | Discovery, compatibility, capability scope. |
| Capability registry | Inventory of capabilities, metadata, contracts and versions. | Coverage, version drift, change-triggered tests. |
| Tool contract | Typed inputs, outputs, authorization and side effects. | Invalid parameters, permission checks, idempotency. |
| Structured output | Model output constrained to a schema. | Schema validation and semantic correctness. |
| Guardrail | Control limiting unsafe or invalid behavior. | False positives, false negatives, failure modes. |
| Sandbox | Isolated execution environment. | Network/file permissions, resource limits. |
| Trace / span | Execution record / individual operation. | Correlation, completeness, redaction. |
| Trajectory evaluation | Assessment of the sequence of actions, not only final output. | Unnecessary calls, unauthorized actions, recovery. |
| Metamorphic testing | Testing expected relationships between transformed inputs and outputs. | Paraphrases, file order, duplicate evidence. |
| LLM-as-judge | A model grading another model's output. | Bias, agreement with humans, calibration. |
| Pass@k / pass^k | At least one success across k trials / all k trials successful, respectively. | Measure both capability and consistency. |
| Canary | Limited rollout to detect regressions. | Compare quality, cost and failure rates before expansion. |

## Reference architecture
User -> API/UI -> identity and policy -> orchestration/harness -> context builder -> model -> tool gateway -> external systems. Memory and retrieval are permission-scoped; trace and evaluation services observe the full execution. Enforce security in deterministic runtime controls as well as model-facing instructions.

## Useful source reading order
OpenAI Practical Guide -> Anthropic Building Effective Agents -> AWS patterns -> Agent Design Pattern Catalogue -> Context Engineering survey -> 2026 Harness Engineering survey and source-code study -> Anthropic Demystifying Evals -> Sensei -> MemoryAgentBench and OWASP.

## Alex Xu / ByteByteGo
The catalog includes official archive downloads and official pages for System Design Interview volumes 1 and 2, Machine Learning System Design Interview, Generative AI System Design Interview and Mobile System Design Interview. Related ByteByteGo titles are not all authored by Alex Xu. Paid books and subscription materials should be obtained through the publisher; this collection is not an exhaustive bibliography of every Alex Xu publication.
