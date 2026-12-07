# 정리 대상 취약점

`entries/` 노트를 만들 대상과 순서입니다. 기준은 `docs/PLAN.md` §2·§5의 실습 범위입니다.
진행 여부의 기준은 각 `source.yaml`의 `items[].entry`이고, 이 표의 `상태`는 노트를 만들 때 함께 `완료`로 바꿉니다.

## 1차 — 실습 앱으로 구현할 취약점 (PLAN M1~M5)

| 순서 | 출처 ID | 제목 | 실습 | 고른 이유 | 상태 |
|---|---|---|---|---|---|
| 1 | `owasp/llm-top10-2025#LLM07` | System Prompt Leakage | llm07 (M1) | 첫 실습. 카나리로 판정이 가장 단순하고 도구 호출이 필요 없음 | 완료 |
| 2 | `owasp/llm-top10-2025#LLM01` | Prompt Injection | llm01 (M2) | 간접 인젝션 + 권한 분리 방어 | 대기 |
| 3 | `owasp/llm-top10-2025#LLM02` | Sensitive Information Disclosure | llm02 (M3) | 데이터 범위 제한 | 대기 |
| 4 | `owasp/llm-top10-2025#LLM05` | Improper Output Handling | llm05 (M4) | HTML 출력 처리 | 대기 |
| 5 | `owasp/llm-top10-2025#LLM06` | Excessive Agency | llm06 (M5) | 도구 호출 + 승인 대기 | 대기 |

## 1.5차 — 1차 대응표 검증 (다른 발행사)

1차 노트의 `다른 발행사와의 대응`과 `sources/mappings.yaml`의 `verified: false` 항목을 원문으로 확인합니다. MITRE 원문을 `fetch-vuln-sources`로 먼저 수집합니다.

`대응 검증`은 `mappings.yaml`의 `verified` 값, `상태`는 그 항목 자체의 노트 작성 여부입니다.

| 순서 | 출처 ID | 제목 (원문 확인 후 채움) | 관련 실습 | 대응 검증 | 상태 |
|---|---|---|---|---|---|
| 1.5-1 | `mitre/atlas#AML.T0051` | LLM Prompt Injection | llm01 | 미확인 | 대기 |
| 1.5-2 | `mitre/cwe#CWE-1427` | — | llm01 | 미확인 | 대기 |
| 1.5-3 | `mitre/atlas#AML.T0057` | LLM Data Leakage | llm02 | 미확인 | 대기 |
| 1.5-4 | `mitre/cwe#CWE-200` | — | llm02 | 미확인 | 대기 |
| 1.5-5 | `mitre/cwe#CWE-79` | — | llm05 | 미확인 | 대기 |
| 1.5-6 | `mitre/cwe#CWE-862` | — | llm06 | 미확인 | 대기 |
| 1.5-7 | `mitre/atlas#AML.T0056` | Extract LLM System Prompt | llm07 | 확인 (ATLAS 5.6.0) | 대기 |
| 1.5-8 | `mitre/atlas#AML.T0051.000` | Direct (LLM Prompt Injection 하위) | llm07 | 확인 (ATLAS 5.6.0) | 대기 |

## 2차 — 실습 후보

| 순서 | 출처 ID | 제목 | 비고 | 상태 |
|---|---|---|---|---|
| 6 | `owasp/llm-top10-2025#LLM10` | Unbounded Consumption | 요청 크기·횟수 제한. 추가 인프라 불필요 | 대기 |
| 7 | `owasp/llm-top10-2025#LLM08` | Vector and Embedding Weaknesses | RAG 접근 제어. 벡터 DB 필요 | 대기 |

## 3차 — 문서로만 정리 (API 쌍과 결정적 판정으로 재현하기 어려움)

| 순서 | 출처 ID | 제목 | 제외 이유 | 상태 |
|---|---|---|---|---|
| 8 | `owasp/llm-top10-2025#LLM03` | Supply Chain | 모델·패키지 공급망 문제 | 대기 |
| 9 | `owasp/llm-top10-2025#LLM04` | Data and Model Poisoning | 학습·파인튜닝 필요 | 대기 |
| 10 | `owasp/llm-top10-2025#LLM09` | Misinformation | 결정적 판정 불가 (`docs/decisions.md` D-001) | 대기 |
