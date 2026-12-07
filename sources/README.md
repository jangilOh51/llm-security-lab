**한국어** | [English](README.en.md)

# sources — 취약점 원문 관리

LLM 보안 취약점을 정의한 **원문 문서를 발행사별로 수집·정리**하는 곳입니다. 실습 앱(`apps/`), 설계서(`docs/specs/`), 공격 데이터(`datasets/attacks/`)는 여기의 항목을 **출처 ID**로 참조합니다.

## 구조

```
sources/
├── README.md                     # 이 문서: 규칙과 발행사 목록 (영문판 README.en.md)
├── mappings.yaml                 # 실습 취약점 ↔ 발행사별 항목 대응표
├── _templates/                   # 새 발행사·문서·항목을 만들 때 복사
│   ├── publisher-README.md       # (+ publisher-README.en.md)
│   ├── source.yaml
│   └── entry.md                  # (+ entry.en.md)
└── <발행사>/                     # 예: owasp, mitre, nist
    ├── README.md                 # 발행사 소개, 문서 목록, 라이선스 요약 (+ README.en.md)
    └── <문서>-<버전>/            # 예: llm-top10-2025 (버전마다 별도 폴더)
        ├── source.yaml           # 문서 메타데이터, 항목 목록, 수집 상태
        ├── original/             # 원문 파일 (재배포가 허용된 경우에만 커밋)
        ├── original-local/       # 재배포 불가 원문의 로컬 사본 (gitignore)
        └── entries/              # 항목별 정리 노트 (예: LLM01.md, LLM01.en.md)
```

## 출처 ID 형식

```
<발행사>/<문서 폴더>#<항목 ID>
```

| 예 | 의미 |
|---|---|
| `owasp/llm-top10-2025#LLM01` | OWASP Top 10 for LLM Applications 2025의 LLM01 |
| `mitre/atlas#AML.T0051` | MITRE ATLAS 기법 AML.T0051 |
| `mitre/cwe#CWE-1427` | CWE-1427 |
| `nist/ai-100-2-e2025` | 문서 전체 참조 (항목 없음) |

계속 갱신되는 지식 베이스(ATLAS, CWE)는 폴더 이름에 버전을 넣지 않고, `source.yaml`의 `version`과 `retrieved`로 시점을 기록합니다.

## 발행사 목록

| 폴더 | 발행사 | 문서 | 상태 |
|---|---|---|---|
| [owasp/](owasp/README.md) | OWASP GenAI Security Project | Top 10 for LLM Applications 2025 | 미수집 |
| [mitre/](mitre/README.md) | MITRE | ATLAS, CWE | 미수집 |
| [nist/](nist/README.md) | NIST | AI 100-2 E2025 (Adversarial ML 분류 체계) | 미수집 |

추가 후보 (필요할 때 `_templates/`로 폴더 생성):
- OWASP의 다른 문서 (에이전트 AI 위협·완화 관련 문서)
- 국내 기관 (KISA, 과학기술정보통신부 등)의 AI 보안 가이드
- 클라우드·AI 기업의 보안 프레임워크 (Google SAIF, Microsoft, CSA 등)
- 사내 보안 가이드 — **커밋하지 않습니다.** 필요하면 `original-local/`만 사용

## 규칙

### 원문과 라이선스

- `source.yaml`의 `license`와 `redistribution`을 **원문을 넣기 전에** 채웁니다.

  | `redistribution` | 원문 파일 위치 | 예 |
  |---|---|---|
  | `allowed` | `original/` (커밋) | CC BY-SA, 퍼블릭 도메인, Apache 2.0 등 |
  | `link-only` | `original-local/` (커밋 안 함) | 재배포가 허용되지 않거나 확인되지 않은 문서 |
  | `unknown` | `original-local/` | 확인 전 기본값 |

- 원문 파일은 **받은 그대로** 둡니다. 수정본·번역본은 `entries/`에 씁니다.
- 원문 파일마다 다운로드 URL, 수집일, SHA-256을 `source.yaml`의 `files`에 기록합니다. 나중에 원문이 바뀌었는지 확인하기 위해서입니다.
- CC BY-SA 문서를 발췌·번역한 `entries/` 노트에는 출처, 라이선스 이름과 URL, 변경 사항을 표기합니다.
- 그런 노트는 저장소 코드의 라이선스와 관계없이 **원문과 같은 라이선스(CC BY-SA 등)**를 따릅니다. 노트의 `출처 표기` 절에 이를 적습니다.

### 버전

- 새 버전이 나오면 **새 폴더**를 만듭니다(예: `llm-top10-2025` → `llm-top10-2027`). 기존 폴더는 지우지 않습니다.
- 실습이 어느 버전을 기준으로 하는지는 `mappings.yaml`에 적습니다.

### 항목 정리 노트 (`entries/<항목 ID>.md`)

- `_templates/entry.md` 형식을 따릅니다(영문판은 `entry.en.md`): 원문 위치·근거 원문, 요약, 원문의 위험 사례·공격 예시·완화책, 다른 발행사와의 대응, 실습 매핑, 실습 관점, 메모, 출처 표기.
- 노트는 `extract-vuln-entry` 스킬로 한 항목씩 만듭니다. 원문 내용과 이 저장소의 해석(`실습 관점`)을 구분해서 씁니다.
- **요약과 해석은 우리 말로** 쓰고, 한국어(`<항목 ID>.md`)와 영어(`<항목 ID>.en.md`) 두 버전을 만듭니다. 원문 발췌는 짧게, 인용 표시와 함께 씁니다.
- 실습과 연결되면 `실습 매핑`에 `lab_id`, 설계서, 공격 ID를 적습니다.

### 대응표 (`mappings.yaml`)

- 실습 취약점의 기본 ID는 **OWASP LLM Top 10 2025**(`llm01` 등)입니다. 다른 발행사의 항목은 대응표로 연결합니다.
- 대응 관계는 원문을 확인한 뒤 `verified: true`로 바꿉니다. 확인 전에는 `false`로 둡니다.
