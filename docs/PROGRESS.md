# 진행 기록

contest-radar(디스코드 공모전 알림 봇)의 작업 기록이다. 새로 이어서 작업할 때 여기부터 읽는다.

- 저장소 브랜치: `feat/contest-radar` → [PR #1](https://github.com/songyang-builders/songyang-discord/pull/1) (열림, 미병합)
- 서버: Songyang-Enginner, 봇 `contest-radar#3268`
- 마지막 갱신: 2026-12-14 (마지막 코드 커밋 `b91fef7`, 2026-12-08)

## 현재 상태

- 국내 5곳·해외 4곳에서 정한 카테고리만 수집하고, **AI 없이 규칙으로 분류**해 포럼 카드로 올린다.
- 테스트: `pytest -q tests/collectors` 95 통과, `pytest -q --ignore=tests/collectors` 311 통과 (conftest가 겹쳐 두 번에 나눠 실행).
- 실제 서버에서 봇을 돌려 확인했다(로컬 PC). 운영 DB 백업: `data/radar.db.pre-rules.bak`.
- 필요한 환경 변수: `DISCORD_TOKEN`, `GUILD_ID` (`.env`, 저장소에 올리지 않음).

## 날짜별 작업

### 12-05 ~ 12-06 · 1차 구현
설계 [contest-radar-design](superpowers/specs/2026-12-05-contest-radar-design.md), 계획 [contest-radar](superpowers/plans/2026-12-05-contest-radar.md)
- 수집기 9개(Dev-Event, 링커리어, 위비티, 씽굿, 공모전코리아, Devpost, CTFtime, itch.io, MLH). robots.txt 준수, 1초 간격.
- 사전필터 → 중복 제거 → 분류(당시 Claude Haiku) → 포럼 카드 + [참여 희망]/[거절] 버튼 → 역할 멘션.
- 운영자 [확정] → 팀원·일정 → 서버 이벤트·프로젝트 채널·#일정 보드. D-7/D-3 리마인드, 주간 다이제스트, 공고 변경 반영.
- Docker + Oracle 무료 티어 배포 가이드(`deploy/oracle.md`). 리뷰 후 수정 다수.

### 12-07 · 포스터 카드, 서버 재구성
설계 [poster-cards](superpowers/specs/2026-12-07-poster-cards-design.md), [server-reorg](superpowers/specs/2026-12-07-server-reorg-design.md)
- 이미지·인기·장소 필드 수집, 포스터형 카드 묶음(썸네일 없으면 분야별 예시 이미지).
- 포럼 태그 통일(상태·분야·방식·지역·기타), 마감 임박·확정 상태 태그.
- `/설치` 멱등 재구성(이름 변경·이동·안내글), 확인 후 삭제하는 `/정리`, 전체 카드 백로그 목록.

### 12-08 · 규칙 기반 수집으로 전환
설계 [rule-based-collection](superpowers/specs/2026-12-08-rule-based-collection-design.md), 계획 [rule-based-collection](superpowers/plans/2026-12-08-rule-based-collection.md)
- **AI 분류 제거**: `anthropic` 의존성, API 키, 토큰 사용량 보고 삭제.
- **분류 규칙**(`contest_radar/pipeline/rules.py`): 사이트 고정 태그 → 제목 키워드 → 사이트 분류 보충 → 없으면 '기타'(멘션 없음). Dev-Event 컨퍼런스·세미나는 '🎤 행사'.
- **수집 카테고리(사용자 선정)**:
  - 공모전코리아: 학문•과학•IT
  - 위비티: 웹/모바일/IT, 게임/소프트웨어, 과학/공학
  - 씽굿: 게임/소프트웨어, 과학
  - 링커리어: 공모전 › 과학/공학
  - Dev-Event: 대회·해커톤·공모전·컨퍼런스·세미나 (모임·교육·부트캠프 제외)
  - 해외 4곳: 전체
- **카드 B안**: 요약·적합도 빼고 가독성 위주(분야·D-day, 접수 마감·대회일·상금·장소·주최·인기만 값이 있을 때).
- **수집처 지도**: [docs/sources](sources/README.md) — 사이트별로 읽는 영역을 색칠한 스냅샷과 필드 표. 다시 찍기: `scripts/snapshot_sources.py` (Devpost는 봇 확인 화면 때문에 그림 없음).
- 운영 DB의 기존 공고를 규칙으로 한 번 다시 분류(카드 2장 다시 그림, '행사' 태그 생성). 이후 그 일회성 코드와 AI 시절 필드(요약·적합도·AI가 뽑은 마감/상금/날짜), `llm_usage` 테이블을 정리했다.

## 내가(Claude) 정한 것

틀렸을 때 생기는 일과 함께 적는다.
1. 키워드는 제목에서만 찾는다(사이트 분류 이름은 안 봄). → 분류 이름에만 단서가 있는 공고는 태그가 덜 붙음.
2. 상금·날짜는 사이트 원본 값만 쓴다. → 예전 AI가 뽑아 둔 값을 갖고 있던 저장 공고 18건은 게시 때 해당 칸이 빠짐.
3. '웹툰', '웹소설'은 웹·앱 키워드에서 뺀다.
4. Devpost는 스냅샷을 찍지 않는다(CAPTCHA는 풀지 않음). 수집은 공식 API라 영향 없음.

## 남은 일

- [ ] **Oracle 배포**: Docker 빌드와 실제 배포는 아직 확인 안 됨. 가이드는 `deploy/oracle.md`.
- [ ] **PR #1 병합** 여부 결정.
- [ ] (미룬 개선) 영문 복수형·붙여 쓴 단어 키워드(Apps, Hackathons, GenAI, OpenAI).
- [ ] (미룬 개선) 위비티: 상세 조회 한도(15건)를 첫 분야가 먼저 씀, 목록 한 쪽 실패 시 세 분야 모두 중단.
- [ ] (미룬 개선) lint 경고 34개(기존 코드, 기능 영향 없음).

## 지키는 규칙

- 비밀값은 `.env`에만. 커밋·출력하지 않는다.
- 푸시·병합은 사용자에게 먼저 묻는다.
- 디스코드 채널·스레드·카테고리 삭제는 사용자 확인 후에만.
- CAPTCHA는 풀지 않는다. Oracle은 무료 티어 안에서.

## 다시 시작할 때

```powershell
.venv/Scripts/python -m pytest -q tests/collectors
.venv/Scripts/python -m pytest -q --ignore=tests/collectors
$env:PYTHONIOENCODING="utf-8"; .venv/Scripts/python -m contest_radar
```
