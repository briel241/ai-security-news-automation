# 국내 AI·정보보안 뉴스 요약 자동화

매일 오전 9시(한국 시간)에 국내 AI 기사와 정보보안 기사를 각각 최대 한 건씩 골라 요약하고 Notion에 저장한다. 어느 한 분야에 새 기사가 없으면 다른 분야만 처리한다.

| 항목 | 설정 |
|---|---|
| 자동화 | Docker Desktop의 n8n Community Edition |
| 생성형 AI | Gemini API `gemini-3.5-flash-lite` |
| 저장 | [Notion 국내 AI·정보보안 보기](https://app.notion.com/p/432ff7e617c6815d811ccd9c0d68da14?v=432ff7e617c681788afd000c09862d4c&source=copy_link) |
| 실행 | 매일 09:00, Asia/Seoul |

## 작업 과정

1. AI타임스와 보안뉴스의 RSS를 병합하고 필수 데이터와 주제를 확인한다.
2. 분야별 최신 후보를 최대 20건씩 남겨 Notion에 한 번 조회한다. 이전에 저장한 기사를 건너뛰고 분야별 최신 기사 한 건을 선택한다.
3. 기사별로 순서대로 Gemini에 요약, 사건 주체, 사건명, 감성 태그를 요청한다.
4. 결과를 검증하고 Notion의 표와 상세 페이지에 저장한다. 표에는 분야, `회사·기관 - 사건` 제목, 한국 시간 기준 발행일, 원문 링크, 감성 태그를 표시한다.
5. 수동 종단간 실행에서 [AI 기사](https://app.notion.com/p/432ff7e617c6810b8185f50e73b0e760)와 [정보보안 기사](https://app.notion.com/p/432ff7e617c681e7938cf7c3170eb297)가 한 건씩 저장되고, 각각 페이지에 원문 제목과 요약이 들어간 것을 확인했다. 이 버전의 첫 오전 9시 예약 실행은 확인 대기 중이다.

초기 과제의 하루 총 한 건 조건은 하루 분야별 한 건, 총 최대 두 건으로 변경했다.

## 주제 필터링

| 주제 | 키워드 예시 | 선택 이유 |
|---|---|---|
| AI | 인공지능, 생성형 AI, AI 에이전트, AI 모델, LLM, 대규모 언어 모델, 머신러닝, 챗GPT, 제미나이, 클로드 | 모델·서비스 출시와 AI 기술 변화를 찾는다. |
| 정보보안 | 침해사고, 랜섬웨어, 취약점, 보안 패치, 정보보호, 사이버 공격, 개인정보 유출, 악성코드, 피싱, 해킹, CVE | 보안 사건과 방어 활동 관련 기사를 찾는다. |

[AI타임스 RSS](https://www.aitimes.com/rss/allArticle.xml)와 [보안뉴스 RSS](https://cdn.boannews.com/rss/gn_rss_allArticle.xml)에서 한국어 기사만 받는다. 제목이나 본문 앞부분에서 국내 지역·기관·기업 단서를 확인하며, 두 분야가 겹치면 제목의 키워드를 먼저 보고 한 분야로 분류한다. 양쪽 제목 신호가 같으면 본문 신호와 매체를 기준으로 삼는다. 국내 관련성과 주제는 키워드 규칙으로 분류하므로 일부 누락이나 오분류가 가능하다. 발행 시각과 75자 이상의 본문 또는 RSS 발췌가 있는 항목만 사용한다.

## 에러 처리와 비용

| 상황 | 처리와 이유 |
|---|---|
| RSS 한 곳 실패 | 다른 피드로 계속 진행한다. 두 곳 모두 실패하면 실패로 기록한다. |
| 후보 없음 또는 모두 중복 | 실행 기록에 사유를 남긴다. 해당 분야는 AI를 호출하지 않는다. |
| RSS·Notion 조회·Gemini 요청 실패 | 최초 시도 후 최대 2회 재시도한다. 기사 처리 단계에서는 한쪽 오류를 기록한 뒤 다음 기사를 계속 처리한다. |
| AI 응답 형식 오류 | 글자 수와 3줄 제한, 감성 값을 검증하고 실패한 기사에는 노션 쓰기를 하지 않는다. |
| Notion 쓰기 실패 또는 타임아웃 | 같은 기사 키를 다시 조회한다. 저장이 확인되면 성공으로 처리하고, 확인되지 않으면 실패로 기록한다. 쓰기 요청은 즉시 반복하지 않는다. |
| 일부 기사만 실패 | 성공한 행은 저장하고, 두 기사 처리가 끝난 뒤 실행 기록에 실패 분야를 남긴다. |

기사 키는 추적 매개변수와 URL 프래그먼트를 제거한 정규화 링크다. 요약과 감성은 같은 요청에서 받고, 정상 처리 시 기사당 AI 요청은 한 번이다.

## 시작 및 검증

1. Docker Desktop을 시작하고 이 폴더에서 `docker compose up -d`를 실행한다. [로컬 n8n](http://localhost:5678)에서 워크플로우 JSON을 가져온다.
2. Notion 내부 연동에 대상 DB의 읽기·쓰기 권한을 부여한다. n8n Header Auth에 Notion은 `Authorization`과 `Bearer <Notion 토큰>`, Gemini는 `x-goog-api-key`와 `<Gemini API 키>`를 설정한다. 각각의 API 노드에 해당 인증 정보를 연결한다.
3. 수동 실행으로 두 분야의 표 행과 상세 페이지를 확인한다. 이미 저장한 후보로 테스트하면 해당 후보의 AI 호출과 저장이 생략된다.
4. 워크플로우 설정에서 시간대를 Asia/Seoul로 확인하고 게시한다. 예약 시각에 PC와 Docker Desktop을 켜 둔다.
5. 제출용 Notion 보기 권한과 화면 캡처에서 계정 이메일·토큰이 드러나지 않는지 확인한다.

## 참고 문서

- [n8n Schedule Trigger](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.scheduletrigger/)
- [n8n Loop Over Items](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.splitinbatches/)
- [Notion 페이지 생성](https://developers.notion.com/reference/post-page)
- [Gemini generateContent API](https://ai.google.dev/api/generate-content)
