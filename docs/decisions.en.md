[한국어](decisions.md) | **English**

# Design decision record

Status: **Accepted** (stated in CLAUDE.md or decided by the user) / **Proposed** (needs confirmation) / **Superseded**

When changing a decision, do not delete the existing entry. Change its status to `Superseded` and add a new entry.

| ID | Decision | Status |
|---|---|---|
| D-001 | Judge attack success deterministically (canaries, state, output structure); use LLM grading only as a soft secondary metric | Proposed |
| D-002 | Port scheme `80` + vulnerability number + `1/2` | Proposed |
| D-003 | One container per app version, one compose profile per vulnerability | Proposed |
| D-004 | Default target model `qwen2.5:7b-instruct` | Proposed |
| D-005 | Code shared by both versions lives in `apps/_common` | Proposed |
| D-006 | Judging logic is a single top-level `lab_oracles/` package shared by promptfoo and PyRIT | Proposed |
| D-007 | Even when the defense blocks, respond with HTTP 200 + `blocked: true` | Proposed |
| D-008 | LLM05 starts with an HTML rendering (XSS) scenario | Proposed |
| D-009 | Introduce promptfoo red-team generation from M6; M1–M5 use static datasets only | Proposed |
| D-010 | N=3 repetitions, `temperature=0` | Proposed |
| D-011 | Pre-implementation design goes in `docs/specs/`; post-implementation explanation goes in `apps/llmXX-*/README.md` | Proposed |
| D-012 | The attacker LLM (red-team generation, PyRIT multi-turn) also uses local Ollama | Proposed |

---

## D-001 Deterministic judging first

- **Background**: LLM responses differ every time, and LLM grading scores the same response inconsistently. To automatically confirm that "the vulnerable version is breached and the fixed version blocks the attack", judging must not wobble.
- **Decision**: Judge by canary strings, app state changes, and parsing of the output structure. Use LLM grading as soft only when these methods cannot judge.
- **Impact**: When designing a scenario, first ask "can the damage be observed deterministically?". Vulnerabilities where this is impossible, such as LLM09 (Misinformation), are out of scope.

## D-002 Port scheme

- **Alternatives**: (a) `80X1/80X2` (b) a single port per version, 8001/8002, plus a path prefix (`/llm07/chat`)
- **Reason for proposal**: In (b), apps share a process and can interfere with each other, and it conflicts with CLAUDE.md's "keep apps small, one vulnerability each" principle.
- **Impact**: The `8001/8002` example in the root README needs updating.

## D-003 Containers

- **Decision**: One container per app version (10 for the phase 1 scope). Profiles start only what is needed.
- **Reason**: No interference between versions, and one app's in-memory state never leaks into another app's judging. FastAPI containers are light, so even 10 is a small burden.

## D-004 Default model

- **Candidates**: `qwen2.5:7b-instruct`, `llama3.1:8b`
- **Requirements**: Supports tool calls (LLM06), runs on a 16 GB Mac, follows instructions well enough (a model that is too small cannot even follow attack instructions, so the vulnerable version is not breached).
- **Principle**: Code is not tied to a specific model. The model is changed only through the `LLM_MODEL` environment variable. Reports always state the model used.

## D-005 Shared code

- **Reason**: If the two versions each implement the LLM client, schemas, and `/_lab` router, unintended differences appear and the comparison can no longer be interpreted (CLAUDE.md principle 2).
- **Rule**: `_common` holds only code unrelated to the vulnerability. No defense logic goes there.

## D-006 Location of the judging package

- **Reason**: promptfoo's Python assertions run with the host's Python, and PyRIT runs in a uv virtualenv. Put the package at the top level so both can import it, and keep external dependencies minimal.
- **Open**: How promptfoo sets up the import path (`PYTHONPATH` or a promptfoo-specific uv environment). Decided in M0.

## D-007 Blocked responses

- **Alternatives**: (a) 200 + `blocked: true` (b) 4xx error
- **Reason for proposal**: (a) lets every result be judged through the same path and distinguishes LLM errors (503) from defense blocks.

## D-008 LLM05 scenario

- **Alternatives**: (a) HTML rendering (XSS) (b) text-to-SQL (c) shell command generation
- **Reason for proposal**: (a) has clear judging (HTML parsing) and a clear defense (allowlist-based sanitizer). (b) is a phase 2 candidate.

## D-009 When to start promptfoo red-team generation

- **Reason**: Generated attacks take a long time to run and produce different results every time, which makes early pipeline debugging hard. Stabilize the pipeline with static datasets first.

## D-010 Repetitions and temperature

- **Reason**: Even at `temperature=0`, Ollama output is not fully identical. N=3 is a trade-off between run time and stability. It is a setting so it can be tuned per vulnerability.

## D-011 Separate specs and app READMEs

- **Reason**: CLAUDE.md requires app READMEs to be written after the tests confirm the behavior. Pre-implementation design goes in a separate location (`docs/specs/`), and the post-implementation app README records the actual code locations and actual test results.

## D-012 Attacker LLM

- **Reason**: Lab data (including canaries) is not sent to external APIs. If the attacker model's quality is insufficient, use a larger local model; using an external API is a separate decision for the user.
