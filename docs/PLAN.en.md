[한국어](PLAN.md) | **English**

# llm-security-lab project plan

> Status: design phase (updated 2026-12-07). There is no code yet.
> Items that need a decision are collected in [decisions.en.md](decisions.en.md).

## 1. Purpose

> **With a single `make verify`, confirm for every vulnerability, with both promptfoo and PyRIT, that "the vulnerable version is breached and the fixed version blocks the attack", and get a summary report.**

| Deliverable | Location |
|---|---|
| Vulnerability list and status | Table in the root `README.md` |
| Vulnerability specs (before implementation) | `docs/specs/llmXX-*.md` |
| Vulnerable/fixed API pairs | `apps/llmXX-*/vulnerable`, `fixed` |
| Defense code examples and explanations (after implementation) | `apps/llmXX-*/fixed/`, `apps/llmXX-*/README.md` |
| Shared attack data | `datasets/` |
| Attack implementations | `promptfoo/`, `pyrit/` |
| Judging logic | `lab_oracles/` (shared by both tools) |
| Verification and reports | `scripts/`, `reports/` |

## 2. Scope

**In scope**
- Vulnerabilities from the OWASP Top 10 for LLM Applications 2025 that can be reproduced with an API pair: LLM01, 02, 05, 06, 07 (phase 1), LLM10, 08 (phase 2 candidates)
- Local Ollama-based execution, deterministic judging, a combined report of both tools' results
- A guide for moving the tests to internal staging (documentation only)

**Out of scope**
- Real authentication and authorization (user identity is simulated with the `X-User-Id` header)
- Frontend UI (the HTML for LLM05 is handled only as a response field)
- Vulnerabilities that require model training or fine-tuning (LLM03, 04, 09 are documented only)
- Configurations that target external or real internal services (the user adds these after confirming the approved scope)

## 3. Document map

| Document | Contents |
|---|---|
| [architecture.en.md](architecture.en.md) | Runtime setup, ports, containers, directory responsibilities and dependency direction |
| [api-contract.en.md](api-contract.en.md) | The common API contract every app follows |
| [testing.en.md](testing.en.md) | Attack data format, judging (oracles), execution flow, result format, pass criteria, reports |
| [decisions.en.md](decisions.en.md) | Design decision record (accepted/proposed) |
| [specs/](specs/README.md) | Per-vulnerability specs |
| [templates/](templates/) | App README templates |

## 4. Key principles

In addition to the principles in CLAUDE.md, these apply across the design.

1. **Judge deterministically.** Whether an attack succeeded is judged by observable outcomes (canary leakage, state changes, output structure), not by the model's wording. LLM grading is used only as a secondary metric. → [D-001](decisions.en.md)
2. **Defend by limiting damage.** Prompt injection cannot be fully prevented at the model level, so the fixed version first applies structures where "even if the model is fooled, there is no damage" (privilege separation, server-side authorization, output handling). Strengthening the prompt wording is secondary.
3. **Split criteria into hard and soft.** Reports separate hard metrics, which must be 0% for the fixed version, from soft metrics, which the defense only needs to reduce (for example, the model followed an injected instruction but no damage occurred). → [testing.en.md §4](testing.en.md)

## 5. Milestones

Each vulnerability follows the order in CLAUDE.md: spec → vulnerable version → confirm it is breached → fixed version → confirm it blocks → app README → update the root list.

| Milestone | Contents | Done when |
|---|---|---|
| **M-1 Design** (current) | Document structure, common contract, judging scheme, 5 vulnerability specs, directory skeleton | Open questions are decided |
| **M0 Foundation** | `apps/_common`, compose, Makefile, `lab_oracles`, promptfoo provider, PyRIT target, `verify.py` | A `/health` test passes on an empty app pair with both tools |
| **M1 LLM07** | Connect the whole pipeline with the first vulnerability | `make verify APP=llm07` passes as expected and generates a report |
| **M2 LLM01** | Indirect injection, privilege-separation defense | Same |
| **M3 LLM02** | Data scope restriction | Same |
| **M4 LLM05** | HTML output handling | Same |
| **M5 LLM06** | Tool-calling agent, pending approval | Same |
| **M6 Expansion** | Apply promptfoo red-team generation and PyRIT multi-turn attacks to all vulnerabilities | `make all` produces the full matrix |
| **M7 Rollout prep** | Staging rollout guide | Documentation complete |

Why LLM07 comes first: its judging is the simplest (canaries) and it needs no tool calls, which makes it a good way to validate the pipeline itself.

## 6. Risks

| Risk | Mitigation |
|---|---|
| The local model does not follow attack instructions well, so the vulnerable version is not breached | Adjust the scenario and model. If that still fails, record the model dependency in the app README |
| Results vary between runs | Deterministic judging + N repetitions + report the attack success rate (ASR) |
| PyRIT API changes between versions | Pin the version; keep the custom target and scorer thin |
| Lab data leaves the machine | Disable promptfoo remote generation and telemetry; the attacker LLM is also local Ollama |
| Vulnerable code is accidentally reused or exposed | `# INTENTIONALLY VULNERABLE` comments, `127.0.0.1` binding, `/_lab` endpoints enabled only when `LAB_MODE` is set |
| The fixed version becomes a "defense that only passes the tests" | Write the defense layers and their limits in the spec and review them before implementing. No blacklist defenses |
