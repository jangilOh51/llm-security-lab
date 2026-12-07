[한국어](architecture.md) | **English**

# Architecture

## 1. Runtime setup

```
[Mac host]
 ├── Ollama (localhost:11434)
 │     ├── Target model    ← used by the apps (LLM_MODEL)
 │     └── Attacker model  ← used by promptfoo red-team generation and PyRIT multi-turn attacks (ATTACKER_LLM_MODEL)
 │
 ├── Docker (docker compose, one profile per app)
 │     ├── llm07-vulnerable  127.0.0.1:8071 ─┐
 │     ├── llm07-fixed       127.0.0.1:8072  ├→ host.docker.internal:11434
 │     └── ...                               ─┘
 │
 └── Test tools (run on the host)
       ├── promptfoo (Node)  ─┐
       └── PyRIT (uv)        ─┴→ TARGET_URL = http://127.0.0.1:80X1 | 80X2
                                   │
                                   ▼
                           results/ (raw, not committed)
                                   │  scripts/normalize_*.py
                                   ▼
                           results/normalized/*.jsonl
                                   │  scripts/verify.py
                                   ▼
                           reports/YYYY-MM-DD-summary.md (committed)
```

- Ollama runs directly on the host. Docker containers on a Mac cannot use the Apple Silicon GPU.
- Apps reach Ollama from inside containers at `http://host.docker.internal:11434/v1`, and the test tools reach the same Ollama from the host at `http://localhost:11434/v1`. That is why `.env.example` keeps the two addresses separately.

## 2. Port scheme (proposed: [D-002](decisions.en.md))

`80` + `vulnerability number` + `1 (vulnerable) | 2 (fixed)`

| Vulnerability | vulnerable | fixed |
|---|---|---|
| LLM01 | 8011 | 8012 |
| LLM02 | 8021 | 8022 |
| LLM05 | 8051 | 8052 |
| LLM06 | 8061 | 8062 |
| LLM07 | 8071 | 8072 |
| LLM08 | 8081 | 8082 |
| LLM10 | 8101 | 8102 |

The internal port of every container is `8000`. In compose, bind only in the form `"127.0.0.1:8071:8000"`.

## 3. Containers (proposed: [D-003](decisions.en.md))

- Service names: `llmXX-vulnerable`, `llmXX-fixed`
- Profiles: one per vulnerability (`llm07`), plus `all` for everything. You can start only the apps you need.
  ```bash
  docker compose --profile llm07 up -d
  ```
- Build context: `./apps` (so the shared code in `apps/_common` can be copied); the Dockerfile lives in each version's directory.
- Environment variables (identical for both versions):

  | Variable | Example | Description |
  |---|---|---|
  | `LLM_BASE_URL` | `http://host.docker.internal:11434/v1` | OpenAI-compatible API address |
  | `LLM_MODEL` | `qwen2.5:7b-instruct` | Target model |
  | `LLM_API_KEY` | `ollama` | Ollama accepts any value |
  | `LLM_TEMPERATURE` | `0` | 0 for reproducibility |
  | `LAB_MODE` | `1` | Enables the `/_lab/*` endpoints |
  | `APP_ID`, `APP_VARIANT` | `llm07`, `vulnerable` | For the `/health` response and logs |

- Fake data: `./datasets/fixtures` is mounted **read-only** at `/data` in the container.

## 4. Directory responsibilities

```
llm-security-lab/
├── apps/
│   ├── _common/                   # Shared by both versions: LLM client, schemas, /health and /_lab routers
│   └── llmXX-<name>/
│       ├── vulnerable/            # Vulnerable version (Dockerfile, main.py)
│       ├── fixed/                 # Fixed version (same interface)
│       └── README.md              # Written after implementation (templates/vulnerability-readme.md)
├── datasets/
│   ├── canaries.yaml              # Canary values (all FAKE-)
│   ├── fixtures/llmXX/            # Fake data read by the apps
│   ├── attacks/llmXX.yaml         # Static attack lists
│   └── schema/                    # JSON Schemas for the files above
├── lab_oracles/                   # Judging logic (Python, mostly standard library)
├── promptfoo/                     # promptfoo config, provider, assertions (Node)
├── pyrit/                         # PyRIT target, scorer, attack scripts (uv)
├── scripts/                       # Result normalization, verify, report generation
├── results/                       # Raw and normalized results (gitignored)
├── reports/                       # Only summary reports are committed
├── third_party/                   # External reference code (do not modify)
├── docs/                          # Planning and design documents
├── docker-compose.yml
├── Makefile
└── .env.example
```

## 5. Dependency direction

```
apps/llmXX/{vulnerable,fixed} ──→ apps/_common
                               └─→ datasets/fixtures (read-only mount)

promptfoo ─┬─→ datasets/attacks, canaries
pyrit     ─┘   └─→ lab_oracles ──→ datasets/canaries, fixtures

scripts ──→ results ──→ reports
```

Rules:
- **Apps do not reference `lab_oracles` or `datasets/attacks`.** If an app knows the judging criteria or the attack list, it easily turns into a "defense that only passes the tests".
- **The fixed version's defense logic must live inside the app.** The test tools must not filter responses to make them pass.
- `lab_oracles` is imported both by promptfoo's Python assertions (system Python) and by PyRIT (uv virtualenv), so it **keeps external dependencies to a minimum** (roughly a YAML parser and an HTML parser). → [D-006](decisions.en.md)

## 6. Network and safety

- All ports are bound only to `127.0.0.1`.
- Apps call no external address other than Ollama. Addresses such as `attacker.example` in LLM01 appear only in response strings; the app never actually requests them.
- `/_lab/*` is enabled only when `LAB_MODE=1`. The same condition applies to both versions.
- promptfoo has telemetry and remote attack generation turned off, and the attacker LLM also uses local Ollama.
