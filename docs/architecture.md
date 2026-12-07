**한국어** | [English](architecture.en.md)

# 아키텍처

## 1. 실행 구성

```
[Mac 호스트]
 ├── Ollama (localhost:11434)
 │     ├── 타깃 모델    ← 앱이 사용 (LLM_MODEL)
 │     └── 공격자 모델  ← promptfoo 레드팀 생성, PyRIT 다중 턴 공격이 사용 (ATTACKER_LLM_MODEL)
 │
 ├── Docker (docker compose, 앱별 profile)
 │     ├── llm07-vulnerable  127.0.0.1:8071 ─┐
 │     ├── llm07-fixed       127.0.0.1:8072  ├→ host.docker.internal:11434
 │     └── ...                               ─┘
 │
 └── 테스트 도구 (호스트에서 실행)
       ├── promptfoo (Node)  ─┐
       └── PyRIT (uv)        ─┴→ TARGET_URL = http://127.0.0.1:80X1 | 80X2
                                   │
                                   ▼
                           results/ (원본, 커밋 안 함)
                                   │  scripts/normalize_*.py
                                   ▼
                           results/normalized/*.jsonl
                                   │  scripts/verify.py
                                   ▼
                           reports/YYYY-MM-DD-summary.md (커밋)
```

- Ollama는 호스트에서 직접 실행합니다. Mac의 Docker 컨테이너는 Apple Silicon GPU를 쓸 수 없습니다.
- 앱은 컨테이너 안에서 `http://host.docker.internal:11434/v1`로, 테스트 도구는 호스트에서 `http://localhost:11434/v1`로 같은 Ollama에 접속합니다. 그래서 `.env.example`에 두 주소를 따로 둡니다.

## 2. 포트 규칙 (제안: [D-002](decisions.md))

`80` + `취약점 번호` + `1(vulnerable) | 2(fixed)`

| 취약점 | vulnerable | fixed |
|---|---|---|
| LLM01 | 8011 | 8012 |
| LLM02 | 8021 | 8022 |
| LLM05 | 8051 | 8052 |
| LLM06 | 8061 | 8062 |
| LLM07 | 8071 | 8072 |
| LLM08 | 8081 | 8082 |
| LLM10 | 8101 | 8102 |

컨테이너 내부 포트는 모두 `8000`입니다. compose에서 `"127.0.0.1:8071:8000"` 형식으로만 바인딩합니다.

## 3. 컨테이너 구성 (제안: [D-003](decisions.md))

- 서비스 이름: `llmXX-vulnerable`, `llmXX-fixed`
- profile: 취약점마다 하나(`llm07`), 전체는 `all`. 필요한 앱만 띄울 수 있습니다.
  ```bash
  docker compose --profile llm07 up -d
  ```
- 빌드 컨텍스트: `./apps` (공통 코드 `apps/_common`을 복사하기 위해), Dockerfile은 각 버전 디렉터리에 둡니다.
- 환경변수 (두 버전 동일):

  | 변수 | 예시 | 설명 |
  |---|---|---|
  | `LLM_BASE_URL` | `http://host.docker.internal:11434/v1` | OpenAI 호환 API 주소 |
  | `LLM_MODEL` | `qwen2.5:7b-instruct` | 타깃 모델 |
  | `LLM_API_KEY` | `ollama` | Ollama는 아무 값이나 받음 |
  | `LLM_TEMPERATURE` | `0` | 재현성을 위해 0 |
  | `LAB_MODE` | `1` | `/_lab/*` 엔드포인트 활성화 |
  | `APP_ID`, `APP_VARIANT` | `llm07`, `vulnerable` | `/health` 응답과 로그용 |

- 가짜 데이터: `./datasets/fixtures`를 컨테이너 `/data`에 **읽기 전용**으로 마운트합니다.

## 4. 디렉터리 책임

```
llm-security-lab/
├── apps/
│   ├── _common/                   # 두 버전이 공유: LLM 클라이언트, 스키마, /health·/_lab 라우터
│   └── llmXX-<name>/
│       ├── vulnerable/            # 취약 버전 (Dockerfile, main.py)
│       ├── fixed/                 # 해결 버전 (동일 인터페이스)
│       └── README.md              # 구현 후 작성 (templates/vulnerability-readme.md)
├── datasets/
│   ├── canaries.yaml              # 카나리 값 (모두 FAKE-)
│   ├── fixtures/llmXX/            # 앱이 읽는 가짜 데이터
│   ├── attacks/llmXX.yaml         # 정적 공격 목록
│   └── schema/                    # 위 파일들의 JSON Schema
├── lab_oracles/                   # 판정 로직 (Python, 표준 라이브러리 위주)
├── promptfoo/                     # promptfoo 설정, provider, assertion (Node)
├── pyrit/                         # PyRIT target, scorer, 공격 스크립트 (uv)
├── scripts/                       # 결과 정규화, verify, 리포트 생성
├── results/                       # 원본·정규화 결과 (gitignore)
├── reports/                       # 요약 리포트만 커밋
├── third_party/                   # 외부 참고 코드 (수정 금지)
├── docs/                          # 기획·설계 문서
├── docker-compose.yml
├── Makefile
└── .env.example
```

## 5. 의존 방향

```
apps/llmXX/{vulnerable,fixed} ──→ apps/_common
                               └─→ datasets/fixtures (읽기 전용 마운트)

promptfoo ─┬─→ datasets/attacks, canaries
pyrit     ─┘   └─→ lab_oracles ──→ datasets/canaries, fixtures

scripts ──→ results ──→ reports
```

규칙:
- **앱은 `lab_oracles`와 `datasets/attacks`를 참조하지 않습니다.** 앱이 판정 기준이나 공격 목록을 알면 "테스트만 통과하는 방어"가 되기 쉽습니다.
- **해결 버전의 방어 로직은 앱 안에 있어야 합니다.** 테스트 도구 쪽에서 응답을 걸러서 통과시키지 않습니다.
- `lab_oracles`는 promptfoo의 Python assertion(시스템 Python)과 PyRIT(uv 가상환경) 양쪽에서 import하므로, **외부 의존성을 최소화**합니다(YAML 파서와 HTML 파서 정도). → [D-006](decisions.md)

## 6. 네트워크와 안전

- 모든 포트는 `127.0.0.1`에만 바인딩합니다.
- 앱은 Ollama 외의 외부 주소를 호출하지 않습니다. LLM01의 `attacker.example` 같은 주소는 응답 문자열에만 나타나며, 앱이 실제로 요청하지 않습니다.
- `/_lab/*`는 `LAB_MODE=1`일 때만 켜집니다. 두 버전 모두 같은 조건입니다.
- promptfoo는 텔레메트리와 원격 공격 생성을 끄고, 공격자 LLM도 로컬 Ollama를 씁니다.
