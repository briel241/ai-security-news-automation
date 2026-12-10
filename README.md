# AI·정보보안 뉴스 요약 자동화

국내 매체 공식 RSS에서 국내 AI 또는 정보보안 기사 한 건을 골라 한국어로 최대 3줄 요약하고, 발행일시와 원문 링크를 Notion에 저장한다.

| 항목 | 설정 |
|---|---|
| 자동화 도구 | Docker Desktop의 n8n Community Edition |
| 생성형 AI | Gemini API, `gemini-3.5-flash-lite` |
| 저장 도구 | Notion 데이터베이스 |
| 실행 시각 | 매일 09:00 (Asia/Seoul) |
| 데이터베이스 | [AI·정보보안 뉴스 요약](https://app.notion.com/p/432ff7e617c6815d811ccd9c0d68da14?v=432ff7e617c681788afd000c09862d4c&source=copy_link) · 공유 링크 |

## 작업 과정

1. Notion에 기사 속성 여섯 개를 정의했다.
2. 국내 매체 두 곳의 RSS에서 제목, 원문 링크, 발행일시와 피드 본문을 수집하도록 n8n 워크플로우를 구성했다.
3. 주제와 필수 필드를 검증하고 최신순 후보에서 저장 이력을 조회한다.
4. 미저장 기사 한 건을 Gemini로 전달해 요약과 감성 태그를 함께 받는다.
5. 샘플 입력으로 기사 선별, 중복 스킵, 3줄 제한과 속성 매핑을 검증했다. 실제 RSS → Gemini → Notion 저장을 수동 실행으로 검증했고, 서울 시간 매일 09시 예약 워크플로우를 게시했다. 첫 09시 예약 실행 기록은 확인 대기 중이다.
6. 2026-12-11에 국내 RSS 두 곳에서 후보를 수집했고, [보안뉴스 기사](https://app.notion.com/p/432ff7e617c681bdbddcdff1853237f0)가 n8n 실행으로 저장된 것을 확인했다. 제출용 노션 표에는 AI타임스와 보안뉴스 기사만 표시한다. Gemini 3.1 Flash-Lite가 일시적인 과부하 오류를 반환해 무료 티어가 있는 Gemini 3.5 Flash-Lite로 변경했다.

## 주제 필터링

| 주제 | 키워드 예시 | 선택 이유 |
|---|---|---|
| AI | 생성형 AI, 인공지능, AI 에이전트, artificial intelligence, generative AI, LLM, large language model, Gemini, Anthropic, ChatGPT, Gemini, Copilot, machine learning | 모델·서비스 출시와 AI 기술 변화를 포함한다. |
| 정보보안 | 침해사고, 랜섬웨어, 취약점, 보안 패치, 정보보호, 사이버 공격, 개인정보 유출, 악성코드, 피싱, 해킹, CVE | 사고·취약점·보안 업데이트를 수집한다. |

제목, RSS 카테고리, 본문 앞부분에 AI 또는 보안 키워드가 있는 한국어 기사를 고른다. [AI타임스 RSS](https://www.aitimes.com/rss/allArticle.xml)와 [보안뉴스 RSS](https://cdn.boannews.com/rss/gn_rss_allArticle.xml)를 사용한다. 기사 제목이나 본문 앞 240자에서 국내 지역·기관·기업 단서를 확인하고, 제목이 해외 지역으로 시작하며 제목에 국내 단서가 없으면 제외한다. 국내 관련성은 키워드 규칙이라 일부 누락이나 오분류가 가능하다. 발행 시각과 75자 이상의 본문 또는 RSS 발췌가 있는 항목만 사용한다. 기사 사이트를 별도로 크롤링하지 않는다.

## 오류 처리와 비용

| 상황 | 처리와 이유 |
|---|---|
| RSS 한 곳 실패 | 다른 피드로 계속 진행한다. 두 곳 모두 실패하면 실행 실패로 남긴다. |
| 후보 없음 또는 모두 중복 | 실행 기록에 사유를 남기고 종료한다. AI 호출 비용이 생기지 않는다. |
| RSS·Notion 조회·Gemini 요청 실패 | 최초 시도 뒤 최대 2회, 2초 간격으로 재시도한다. 계속 실패하면 이후 단계로 진행하지 않는다. |
| AI 응답 형식 오류 | 실행 실패로 남긴다. 3줄 제한과 감성 태그 규칙을 충족한 결과만 저장한다. |
| Notion 쓰기 실패 또는 타임아웃 | 같은 기사 키를 다시 조회한다. 이미 저장됐으면 성공으로 확인하고, 없으면 실패로 기록한다. 쓰기 요청을 즉시 반복하지 않아 응답 유실 시 중복 생성을 줄인다. |

기사 키는 추적 매개변수와 URL 프래그먼트를 제거한 정규화 링크다. 최신 후보 최대 20건을 한 번에 조회하고 미저장 기사 한 건만 선택한다. 요약과 감성은 같은 AI 요청에서 받고, 수동 검증은 예약 실행과 겹치지 않게 한다.

## 시작 및 검증

1. Docker Desktop을 시작한 뒤 `compose.yaml`이 있는 폴더에서 `docker compose up -d`를 실행한다. [로컬 n8n](http://localhost:5678)에서 관리자 계정을 설정하고 워크플로우 JSON을 가져온다. Notion 내부 연동에 이 DB의 읽기·쓰기 접근을 부여한다.
2. n8n에 Header Auth 인증 정보 두 개를 만든다. Notion은 헤더 이름 `Authorization`과 값 `Bearer <Notion 토큰>`을 입력한다. Gemini는 헤더 이름 `x-goog-api-key`와 값 `<Gemini API 키>`를 입력한다. Notion 인증 정보를 세 개의 Notion API 노드에, Gemini 인증 정보를 요약 노드에 연결한다.
3. 수동 실행 후 Notion 표의 네 필수 속성과 감성 태그를 확인한다. 중복 검증에서는 같은 기사 하나만 입력하고, 두 번째 실행이 중복 종료되는지 확인한다.
4. 워크플로우를 게시한 뒤 예약 실행이 성공했는지 확인한다. 제출자 권한이 없는 브라우저에서 Notion 보기 링크를 확인한다.
5. 예약 시각에 PC와 Docker Desktop을 켜 둔다. 실제 n8n 캔버스와 저장된 Notion 표를 각각 캡처해 `워크플로우구조.png`, `노션DB저장결과.png`로 추가한다. 계정 이메일과 인증 정보가 보이는 화면은 제외한다.

## 참고 문서

- [n8n Schedule Trigger](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.scheduletrigger/)
- [Notion 데이터 소스 조회](https://developers.notion.com/reference/query-a-data-source)
- [Gemini generateContent API](https://ai.google.dev/api/generate-content)

