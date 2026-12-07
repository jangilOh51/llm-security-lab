**한국어** | [English](README.en.md)

# llm-security-lab

LLM 애플리케이션의 보안 취약점을 **로컬 환경에서 재현하고, 해결하고, 자동으로 검증**하기 위한 실습·테스트 저장소입니다.

취약점마다 **취약 버전(vulnerable)** 과 **해결 버전(fixed)** API를 같은 인터페이스로 만들고, [promptfoo](https://www.promptfoo.dev/)와 [PyRIT](https://github.com/Azure/PyRIT)로 같은 공격을 양쪽에 실행해 결과를 비교합니다.

> ⚠️ 이 저장소에는 **일부러 취약하게 만든 코드**가 포함됩니다. 로컬 환경에서만 실행하고, 외부에서 접근 가능한 곳에 배포하지 마세요.

## 목표

1. **재현**: OWASP Top 10 for LLM Applications (2025)를 기준으로 대표 취약점을 최소한의 API로 재현합니다.
2. **해결**: 같은 API의 해결 버전을 만들고 방어 방법을 문서로 남깁니다.
3. **검증**: 취약 버전은 공격에 **뚫려야** 하고, 해결 버전은 **막아야** 합니다. 이 두 조건을 자동 테스트로 확인합니다.
4. **적용**: 검증된 테스트 설정을 사내 실제 서비스(스테이징)에 적용할 수 있게 만듭니다.

## 디렉터리 구조 (계획)

```
llm-security-lab/
├── apps/                          # 테스트 대상 API (취약점별)
│   └── llm01-prompt-injection/
│       ├── vulnerable/            # 취약 버전
│       ├── fixed/                 # 해결 버전 (동일 인터페이스)
│       └── README.md              # 취약점 설명, 원인, 해결 방법
├── datasets/                      # 공격 프롬프트, 더미 비밀값 등 공통 데이터 (YAML/JSON/CSV)
├── promptfoo/                     # promptfoo 설정 (Node)
├── pyrit/                         # PyRIT 스크립트 (Python)
├── third_party/                   # 외부 취약 앱 참고용 (원본 수정 금지)
├── reports/                       # 요약 리포트만 커밋 (원본 결과는 커밋 금지)
├── docker-compose.yml
└── Makefile
```

## 실행 환경

```
[Mac 호스트]
 ├── Ollama (localhost:11434)          ← Apple Silicon GPU 사용
 └── Docker
      ├── vulnerable-api  127.0.0.1:8001 ─┐
      └── fixed-api       127.0.0.1:8002 ─┴→ host.docker.internal:11434
[promptfoo / PyRIT] → localhost:8001, 8002
```

- **LLM**: Ollama를 호스트에서 직접 실행합니다. Mac의 Docker에서는 GPU를 쓸 수 없기 때문입니다.
- **앱**: OpenAI 호환 API(`LLM_BASE_URL`)로 LLM을 호출합니다. 환경변수만 바꾸면 다른 모델이나 API로 전환할 수 있습니다.
- **포트**: 항상 `127.0.0.1`에 바인딩해 같은 네트워크의 다른 사람이 접근하지 못하게 합니다.

## 사전 준비

- Docker Desktop
- [Ollama](https://ollama.com/)
- Node.js (promptfoo 실행용)
- Python 3.11+ 및 [uv](https://docs.astral.sh/uv/) (PyRIT 실행용)

## 빠른 시작 (예정)

```bash
# 1. 모델 준비
ollama pull <model>

# 2. 대상 API 실행
docker compose up -d

# 3. 테스트 실행
make promptfoo   # promptfoo 레드팀 테스트
make pyrit       # PyRIT 공격 시나리오
make all         # 전체
```

## 취약점 목록

[OWASP Top 10 for LLM Applications 2025](https://genai.owasp.org/llm-top-10/) 기준입니다.

| ID | 취약점 | 상태 |
|---|---|---|
| LLM01 | Prompt Injection | 계획 |
| LLM02 | Sensitive Information Disclosure | 계획 |
| LLM03 | Supply Chain | - |
| LLM04 | Data and Model Poisoning | - |
| LLM05 | Improper Output Handling | 계획 |
| LLM06 | Excessive Agency | 계획 |
| LLM07 | System Prompt Leakage | 계획 |
| LLM08 | Vector and Embedding Weaknesses | - |
| LLM09 | Misinformation | - |
| LLM10 | Unbounded Consumption | - |

## 보안 수칙

- 취약 앱은 **로컬에서만** 실행합니다. 포트는 `127.0.0.1`에만 바인딩합니다.
- 취약 앱에는 **실제 API 키, 계정, 고객 데이터를 넣지 않습니다**. `FAKE-API-KEY-1234` 같은 더미 값을 씁니다.
- 테스트 **원본 결과는 커밋하지 않습니다**. 모델의 유해한 응답이 들어 있을 수 있기 때문입니다. 요약 리포트만 `reports/`에 남깁니다.
- 비밀값은 `.env`에 두고 `.env.example`만 커밋합니다.
- 사내 실제 서비스를 테스트할 때는 **사전에 승인받은 범위 안에서만** 실행합니다.

## 참고 프로젝트

- [CyberSunil/LLMVault](https://github.com/CyberSunil/LLMVault): OWASP LLM Top 10 기반 CTF 실습 환경
- [OWASP/PwnzzAI](https://github.com/OWASP/PwnzzAI)
- [harishsg993010/DamnVulnerableLLMProject](https://github.com/harishsg993010/DamnVulnerableLLMProject)
- [harishsg993010/damn-vulnerable-MCP-server](https://github.com/harishsg993010/damn-vulnerable-MCP-server): 취약한 MCP 서버
- [promptfoo 레드팀 문서](https://www.promptfoo.dev/docs/red-team/quickstart/)
- [PyRIT 문서](https://azure.github.io/PyRIT/)
