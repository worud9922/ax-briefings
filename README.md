# AI·AX 모닝 브리핑 아카이브

제조·장비 기업 AX 기획, 사내 시스템 개발·배포·운영, AI 보안, 클로드·AI 코딩 실전 팁을 매일 정리한 아카이브입니다. 노트북에서 바로 꺼내 볼 수 있게 날짜별 마크다운으로 보관합니다.

2026-12-22부터는 세 트랙으로 나눠 보관합니다: `briefings/`(AI·AX 사내 적용·보안·운영), `dx-ax-ideas/`(DX·AI·AX 과제·신사업 발굴), `llm-recipes/`(LLM 실전 레시피). 2026-12-21 이전은 `briefings/` 한 파일에 담겨 있습니다.

## 날짜별 목차

| 날짜 | 핵심 주제 | 파일 링크 |
|---|---|---|
| 2027-01-01 | 한국원자력연구원 온프레미스 'KAERI AI 에이전트 포털'(AtomicGPT 위 문서·CAD·CUPID/PRAGMA 코드, 시범 11일 하루 약 3억 토큰) · 조달청 직원이 만든 AI 에이전트 6종과 '조달 AI 업무포털'(부정당제재 심의안 1주일→1~2일, 기술·품질 대비표 위원 91% 도움) · 카카오 AI 에이전트 결제·계약·삭제·외부 발송 전 사람 승인(SPIRIT·NORMA, 목적·권한·자율성·최대 피해 범위 사전 기록) + 레인시큐리티 기억 조작 모의 해킹·IBM/포네몬 21%·92% · 에이아이매틱스 AIM-T1(검사 세팅 72시간→4시간, 양품 3~5개로 검사 모델, 75,000개/일·유출 0.001% 미만·과검 3.1%·생산성 26%↑, CES 2027 혁신상 2부문) · 산업안전 AI '에지키퍼' 4사 공동사업(CCTV+설비 데이터+위험성평가·통번역, 구독형 검토) · Claude Code /goal 완료 조건은 스펙 항목·뮤테이션(27줄 모듈 33회 실험) · 폐지된 규칙 한 줄이 확인 역할 서브에이전트를 12/12 오판(find_retired.py) | [브리핑](briefings/2027-01-01.md) · [신사업](dx-ax-ideas/2027-01-01.md) · [LLM 레시피](llm-recipes/2027-01-01.md) |
| 2026-12-31 | 동원그룹 AI 직원 108개에 사번·사원증(연 최대 1,000만 원 인센티브·35만 시간 절감) · Claude Code 사내 배포 managed settings 실전(git push --force 사고 후 회사가 선을 잠금) · 공공분야 AI에이전트 전화상담 긴급 가이드라인(주간 117만 명·50배, 본인확인 상담은 AI에 안 답함) · 삼성정밀 불량 예방 AI(비전 AI + 토크·압력, 정상 속 이상징후) · 포스코DX×더존비즈온 피지컬 AI·MES + ERP '옴니이솔' 결합 · 밤샘 Claude Code Stop hook·PreToolUse hook(night-loop) · 메일 함정 0/30 vs 27/30 + '읽은 뒤'만 묻는 taint hook | [브리핑](briefings/2026-12-31.md) · [신사업](dx-ax-ideas/2026-12-31.md) · [LLM 레시피](llm-recipes/2026-12-31.md) |
| 2026-12-30 | 삼성전자 DX 업무용 AI 에이전트 '스피카' · AI 사원의 '묻고 기다리기' 한 줄(Stock) · Anthropic 숨은 기기 지문 수집기 Umber Finch(개인 플랜 10% 미만·팀·엔터프라이즈 제외) + 금융보안원 AI 에이전트 레드팀 4분류 28항목 · 클레로보틱스 3D 비전 표준 SW '클레플로'(현대차 울산 EV·일본 완성차) · 아이제라 승인형 멀티 AI 에이전트(풀무원 두부·점도 센서) · 편집 직후 빨리 실패하는 PostToolUse 훅(astint) · 교열·독자테스트·편집 서브에이전트 분업(원문 인용 필수) | [브리핑](briefings/2026-12-30.md) · [신사업](dx-ax-ideas/2026-12-30.md) · [LLM 레시피](llm-recipes/2026-12-30.md) |
| 2026-12-29 | Claude Code 권한·hooks는 쓰는 법만 보고 샌드박스로 Bash 동작을 묶기(요코하마은행) · 대화 없이 훅으로 Claude Code 토큰 자동 계측(키카가쿠) · UI-TARS MCP CVE-2026-81735 CVSS 10.0 실제 악용 · 현대위아×카본식스 피지컬 AI 턴키·다크팩토리 247 · 웨이징 3D 1100℃ 열간 단조 온라인 측정 1억 위안 A1 · CLAUDE.md는 언제 읽히나(암호 3개) · 30개 업무의 업무 하네스 | [브리핑](briefings/2026-12-29.md) · [신사업](dx-ax-ideas/2026-12-29.md) · [LLM 레시피](llm-recipes/2026-12-29.md) |
| 2026-12-28 | 권한 없는 허브 에이전트(콜로플 William) · Claude Code 버그 30건 자동화 구조 · AI 보안 주간(pymilvus·PromptLayer·skills.sh) · 일본 제조 AI 281조·AI 검사 설비 보조금(KOTRA) · 200+ 에이전트로 기간계 6개월(사카타노타네) · 절차 대신 목적을 쓰면 고친다 · PreToolUse 훅은 JSON additionalContext로 | [브리핑](briefings/2026-12-28.md) · [신사업](dx-ax-ideas/2026-12-28.md) · [LLM 레시피](llm-recipes/2026-12-28.md) |
| 2026-12-27 | 소프트웨어 팩토리 3기둥 · 창구 하나에 병렬 스레드(Claude Projects) · OpenAI 프리빌트 에이전트 데이터 경계 · 만드는 과정의 품질 AI(이루비) · 공급망 멀티 에이전트(히타치) · Opus 5.6엔 사정을 · 더 큰 일 맡기기 12가지(Addy Osmani) | [브리핑](briefings/2026-12-27.md) · [신사업](dx-ax-ideas/2026-12-27.md) · [LLM 레시피](llm-recipes/2026-12-27.md) |
| 2026-12-26 | 비개발자도 Claude로 PR·머지(TERASS) · AI 전에 개발 플로우부터(Studyplus) · README가 연 MCP 서버(298건 중 30건) · 하드웨어 그대로 SW 설정으로 품목 전환(우림아이씨티) · 검사 항목 1,500개의 관계(에이아이비즈) · Claude Code 12개 메커니즘 이름 · /batch 5~30 워크트리·PR | [브리핑](briefings/2026-12-26.md) · [신사업](dx-ax-ideas/2026-12-26.md) · [LLM 레시피](llm-recipes/2026-12-26.md) |
| 2026-12-25 | 현업이 만든 에이전트 3,415개(한화생명) · 일기통관 Claude Code 워크플로(ぐるなび) · 에이전트 피해 범위 6통제 · 제조기술 외부 판매 누적 1조 2,000억(LG전자) · 로봇 검증 시뮬레이터+3D 관제(비전스페이스) · OpenSpec 스펙 주도+복잡도별 리뷰 · 세션 5개 병렬+핸드오프 노트 | [브리핑](briefings/2026-12-25.md) · [신사업](dx-ax-ideas/2026-12-25.md) · [LLM 레시피](llm-recipes/2026-12-25.md) |
| 2026-12-24 | 사내 바이브코딩 플랫폼 구조(AI Builder) · 반증하는 AI 코드리뷰 · 도구 호출 앞단 보안 검문 · 포스코DX AI 외부 판매 · 웨이온 엣지 VLM 검사 · Gather·Act·Verify 3칸 진단 · 5칸 프롬프트 스펙 | [브리핑](briefings/2026-12-24.md) · [신사업](dx-ax-ideas/2026-12-24.md) · [LLM 레시피](llm-recipes/2026-12-24.md) |
| 2026-12-23 | 국내 추론 AI 코딩 에이전트(캐스트AI×KT) · 현업이 만드는 에이전트 플랫폼(하나 AX 허브) · 에이전트 보안 2% · 검사 규칙을 현장이 쓰는 비전검사 SW · 장비 교체 없는 AI 재판정+MLOps · Fork·Read·Undo 3문항 · 스킬 vs 서브에이전트 | [브리핑](briefings/2026-12-23.md) · [신사업](dx-ax-ideas/2026-12-23.md) · [LLM 레시피](llm-recipes/2026-12-23.md) |
| 2026-12-22 | Opus 5.6·Sonnet 5.6 기본 전환 · 표준 DB+로컬 LLM RAG 내재화 · MCP 도구 오염 5.5% · 인터엑스 구독 수익화 · 장비→AI 품질모델·MLOps · Claude Code 기획서 주장 표 | [브리핑](briefings/2026-12-22.md) · [신사업](dx-ax-ideas/2026-12-22.md) · [LLM 레시피](llm-recipes/2026-12-22.md) |
| 2026-12-21 | 제조업 자율운영 로드맵·AI 팩토리 성과 · 에이전틱 AI 얼라이언스 335개사 · 여기어때 AX 1년(통제→승인) · AI 에이전트 내부통제 실험 · Claude Code 2.1.353 게이트웨이 401 | [briefings/2026-12-21.md](briefings/2026-12-21.md) |
| 2026-12-20 | 현업이 만드는 AI 도구(노코드 에이전트·Quick Apps) · MCP 서버 보안 점검 도구 · Claude Code self-hosted Agent Proxy | [briefings/2026-12-20.md](briefings/2026-12-20.md) |
| 2026-12-19 | 에이전트 팀(반도체 3사 21종) · Proxmox AI 인프라 · LiteLLM 치명 권고 2건 · MCP 서버 스킬 정식 출시 | [briefings/2026-12-19.md](briefings/2026-12-19.md) |
| 2026-12-18 | 고객 사양 검토 2주→1시간 · '가성불량' AI · MLOps 템플릿·파이프라인 · CI/CD 러너 격리 · Claude Code 파워 유저 팁 | [briefings/2026-12-18.md](briefings/2026-12-18.md) |
| 2026-12-17 | 조색 노하우 데이터화 · 포스코 AI 조정 제안 · LLM 게이트웨이 · 바이브 코딩 거버넌스 3계층 · Claude Code v2.1.349 | [briefings/2026-12-17.md](briefings/2026-12-17.md) |
| 2026-12-16 | 네이버 '버드' 출시 · 사내 데이터 MCP 연결 · AI 개발 공수 32.7% 절감 · 장비 진단 SW 업데이트 공격 · Claude Code v2.1.348 | [briefings/2026-12-16.md](briefings/2026-12-16.md) |
| 2026-12-15 | GMP QA 에이전트 · 구매 단가 조회 50분→20초 · 근태·급여 내재화 · Vite 개발서버 취약점 · Claude Code v2.1.347 | [briefings/2026-12-15.md](briefings/2026-12-15.md) |
| 2026-12-14 | EY AI 도입 조사(95% vs 35%) · LG전자 R&D 검색 · 사내 GPU 오픈모델 3.4배 절감 · PostHog 키 329개 유출 · 검사 훅 | [briefings/2026-12-14.md](briefings/2026-12-14.md) |
| 2026-12-13 | LangChain 라우팅 비용 42% 절감 · GPT-5·o3 종료 · 주변 부품 보안 3건 · Cloudflare Infire · security-audit · Ponytail 5 | [briefings/2026-12-13.md](briefings/2026-12-13.md) |
| 2026-12-12 | GPT-6.3 Astra · CJ온스타일 클로드 엔터프라이즈 · GitLab 프롬프트 주입 · ClickFix+OpenCode · pi_agent_rust · Claude Code v2.1.346 | [briefings/2026-12-12.md](briefings/2026-12-12.md) |
| 2026-12-11 | 클로드 듀엣 정식 출시 · MS 오토파일럿·AWS 퀵 독스 · OpenClaw 메일 주입 · 되짚기 어려운 지시문 3건 · vLLM Rust · Claude Code v2.1.345 | [briefings/2026-12-11.md](briefings/2026-12-11.md) |
| 2026-12-10 | 구글 Gemini 에이전트·미니 · 에이전트 컨텍스트 표준화 · NHI 거버넌스 · Mops Stealer 3,500건 · Rust 3바이너리 RAM 98.6배 절감 · Claude Code 2.1.341 | [briefings/2026-12-10.md](briefings/2026-12-10.md) |
| 2026-12-09 | 한컴 에이전틱 OS 베타 · Gemini 4 기업 사례 · OpenAI Dotmail · ReLeak(코파일럿) · Unit 42 531개 도메인 · TorcLM · Claude Code 2.1.340 | [briefings/2026-12-09.md](briefings/2026-12-09.md) |

## 폴더 구조

```
.
├── README.md
├── briefings/
│   ├── 2026-12-09.md
│   ├── ...
│   ├── 2026-12-21.md
│   ├── 2026-12-22.md        # 트랙 1 · AI/AX 브리핑
│   ├── 2026-12-23.md        # 트랙 1 · AI/AX 브리핑
│   ├── 2026-12-24.md        # 트랙 1 · AI/AX 브리핑
│   ├── 2026-12-25.md        # 트랙 1 · AI/AX 브리핑
│   ├── 2026-12-26.md        # 트랙 1 · AI/AX 브리핑
│   ├── 2026-12-27.md        # 트랙 1 · AI/AX 브리핑
│   ├── 2026-12-28.md        # 트랙 1 · AI/AX 브리핑
│   ├── 2026-12-29.md        # 트랙 1 · AI/AX 브리핑
│   ├── 2026-12-30.md        # 트랙 1 · AI/AX 브리핑
│   ├── 2026-12-31.md        # 트랙 1 · AI/AX 브리핑
│   └── 2027-01-01.md        # 트랙 1 · AI/AX 브리핑
├── dx-ax-ideas/
│   ├── 2026-12-22.md        # 트랙 2 · DX·AI·AX 과제·신사업 발굴
│   ├── 2026-12-23.md        # 트랙 2 · DX·AI·AX 과제·신사업 발굴
│   ├── 2026-12-24.md        # 트랙 2 · DX·AI·AX 과제·신사업 발굴
│   ├── 2026-12-25.md        # 트랙 2 · DX·AI·AX 과제·신사업 발굴
│   ├── 2026-12-26.md        # 트랙 2 · DX·AI·AX 과제·신사업 발굴
│   ├── 2026-12-27.md        # 트랙 2 · DX·AI·AX 과제·신사업 발굴
│   ├── 2026-12-28.md        # 트랙 2 · DX·AI·AX 과제·신사업 발굴
│   ├── 2026-12-29.md        # 트랙 2 · DX·AI·AX 과제·신사업 발굴
│   ├── 2026-12-30.md        # 트랙 2 · DX·AI·AX 과제·신사업 발굴
│   ├── 2026-12-31.md        # 트랙 2 · DX·AI·AX 과제·신사업 발굴
│   └── 2027-01-01.md        # 트랙 2 · DX·AI·AX 과제·신사업 발굴
└── llm-recipes/
    ├── 2026-12-22.md        # 트랙 3 · LLM으로 해 볼 만한 것
    ├── 2026-12-23.md        # 트랙 3 · LLM으로 해 볼 만한 것
    ├── 2026-12-24.md        # 트랙 3 · LLM으로 해 볼 만한 것
    ├── 2026-12-25.md        # 트랙 3 · LLM으로 해 볼 만한 것
    ├── 2026-12-26.md        # 트랙 3 · LLM으로 해 볼 만한 것
    ├── 2026-12-27.md        # 트랙 3 · LLM으로 해 볼 만한 것
    ├── 2026-12-28.md        # 트랙 3 · LLM으로 해 볼 만한 것
    ├── 2026-12-29.md        # 트랙 3 · LLM으로 해 볼 만한 것
    ├── 2026-12-30.md        # 트랙 3 · LLM으로 해 볼 만한 것
    ├── 2026-12-31.md        # 트랙 3 · LLM으로 해 볼 만한 것
    └── 2027-01-01.md        # 트랙 3 · LLM으로 해 볼 만한 것
```

- `briefings/YYYY-MM-DD.md` — AI 사내 개발·배포·운영, 사내 AI 보안·거버넌스. 2026-12-21 이전 하루치 전체 파일도 여기에 있습니다.
- `dx-ax-ideas/YYYY-MM-DD.md` — 제조·장비·비전검사·스마트팩토리 기업의 외부 판매·번들·구독 수익화 사례와 신사업 아이디어(고객 문제·수익모델 힌트·도메인 접목 아이디어).
- `llm-recipes/YYYY-MM-DD.md` — 15~30분 안에 따라 해 볼 수 있는 LLM 실전 레시피·실험.

각 항목 끝에는 확인한 원문 URL을 그대로 달아 두었습니다.
