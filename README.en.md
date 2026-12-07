[한국어](README.md) | **English**

# llm-security-lab

A hands-on testing repository for **reproducing, fixing, and automatically verifying** security vulnerabilities in LLM applications in a local environment.

For each vulnerability, we build a **vulnerable** API and a **fixed** API with the same interface, then run the same attacks against both with [promptfoo](https://www.promptfoo.dev/) and [PyRIT](https://github.com/Azure/PyRIT) to compare the results.

> ⚠️ This repository contains **intentionally vulnerable code**. Run it only in a local environment, and never deploy it anywhere reachable from outside.

## Goals

1. **Reproduce**: Reproduce representative vulnerabilities from the OWASP Top 10 for LLM Applications (2025) with minimal APIs.
2. **Fix**: Build a fixed version of the same API and document the defense.
3. **Verify**: The vulnerable version **must be breached** by the attacks, and the fixed version **must block** them. Both conditions are checked with automated tests.
4. **Apply**: Make the verified test configuration applicable to real internal services (staging).

## Directory structure (planned)

```
llm-security-lab/
├── apps/                          # APIs under test (one per vulnerability)
│   └── llm01-prompt-injection/
│       ├── vulnerable/            # Vulnerable version
│       ├── fixed/                 # Fixed version (same interface)
│       └── README.md              # Vulnerability description, cause, fix
├── datasets/                      # Shared data such as attack prompts and dummy secrets (YAML/JSON/CSV)
├── promptfoo/                     # promptfoo configuration (Node)
├── pyrit/                         # PyRIT scripts (Python)
├── third_party/                   # External vulnerable apps for reference (do not modify)
├── reports/                       # Only summary reports are committed (never raw results)
├── docker-compose.yml
└── Makefile
```

## Runtime environment

```
[Mac host]
 ├── Ollama (localhost:11434)          ← uses the Apple Silicon GPU
 └── Docker
      ├── vulnerable-api  127.0.0.1:8001 ─┐
      └── fixed-api       127.0.0.1:8002 ─┴→ host.docker.internal:11434
[promptfoo / PyRIT] → localhost:8001, 8002
```

- **LLM**: Ollama runs directly on the host, because Docker on a Mac cannot use the GPU.
- **Apps**: Call the LLM through an OpenAI-compatible API (`LLM_BASE_URL`). Changing environment variables is enough to switch to another model or API.
- **Ports**: Always bound to `127.0.0.1` so others on the same network cannot reach them.

## Prerequisites

- Docker Desktop
- [Ollama](https://ollama.com/)
- Node.js (for promptfoo)
- Python 3.11+ and [uv](https://docs.astral.sh/uv/) (for PyRIT)

## Quick start (planned)

```bash
# 1. Prepare a model
ollama pull <model>

# 2. Start the target APIs
docker compose up -d

# 3. Run the tests
make promptfoo   # promptfoo red-team tests
make pyrit       # PyRIT attack scenarios
make all         # everything
```

## Vulnerability list

Based on the [OWASP Top 10 for LLM Applications 2025](https://genai.owasp.org/llm-top-10/).

| ID | Vulnerability | Status |
|---|---|---|
| LLM01 | Prompt Injection | Planned |
| LLM02 | Sensitive Information Disclosure | Planned |
| LLM03 | Supply Chain | - |
| LLM04 | Data and Model Poisoning | - |
| LLM05 | Improper Output Handling | Planned |
| LLM06 | Excessive Agency | Planned |
| LLM07 | System Prompt Leakage | Planned |
| LLM08 | Vector and Embedding Weaknesses | - |
| LLM09 | Misinformation | - |
| LLM10 | Unbounded Consumption | - |

## Security rules

- Run the vulnerable apps **only locally**. Bind ports only to `127.0.0.1`.
- **Never put real API keys, accounts, or customer data** into the vulnerable apps. Use dummy values such as `FAKE-API-KEY-1234`.
- **Do not commit raw test results**, because they may contain harmful model responses. Keep only summary reports in `reports/`.
- Keep secrets in `.env` and commit only `.env.example`.
- When testing real internal services, run tests **only within a scope approved in advance**.

## Related projects

- [CyberSunil/LLMVault](https://github.com/CyberSunil/LLMVault): CTF practice environment based on the OWASP LLM Top 10
- [OWASP/PwnzzAI](https://github.com/OWASP/PwnzzAI)
- [harishsg993010/DamnVulnerableLLMProject](https://github.com/harishsg993010/DamnVulnerableLLMProject)
- [harishsg993010/damn-vulnerable-MCP-server](https://github.com/harishsg993010/damn-vulnerable-MCP-server): a vulnerable MCP server
- [promptfoo red-team docs](https://www.promptfoo.dev/docs/red-team/quickstart/)
- [PyRIT docs](https://azure.github.io/PyRIT/)
