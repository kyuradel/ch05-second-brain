# ch05-silicon-valley-vibe-coding-technique

Claude Code로 운영하는 Obsidian 기반 "세컨드 브레인" 위키입니다. AI/LLM 엔지니어링 관련 자료(유튜브 스크립트, 아티클 등)를 모아두고, 에이전트가 이를 지식베이스로 정리·유지보수하는 과정을 보여주는 데모입니다.

## 개요

- **raw/ + wiki/ 2단 구조**: 원본 자료는 `raw/`에 쌓아두고 건드리지 않고, `wiki/`는 에이전트가 계속 만들고 다듬는 지식베이스입니다. 매번 원본을 다시 읽고 해석하는 대신, 한 번 정리한 wiki를 재사용합니다.
- **스키마 기반 운영**: 페이지 타입(Source/Concept/Model/Person/Company/Note)과 템플릿, 그리고 Ingest/Query/Lint 세 가지 작업 규칙이 [`schema.md`](schema.md)에 정의되어 있습니다. 에이전트는 작업 전 항상 이 파일을 먼저 읽습니다.
- **Claude Code 연동**: 루트의 [`CLAUDE.md`](CLAUDE.md)가 이 폴더의 성격을 알려주고, `commands/`의 슬래시 커맨드(`/wiki-ingest`, `/wiki-query`, `/wiki-lint`, `/ai-readiness-cartography`)와 `.claude/skills/`의 스킬, `.claude-plugin/`의 팀 플러그인(`second-brain-wiki`)으로 같은 작업을 커맨드·스킬·플러그인 세 가지 방식으로 노출합니다.

![raw/에서 ingest로 wiki/ 페이지가 만들어지고, query는 wiki를 먼저 검색하다 세부 확인시 raw로 돌아가며, lint는 wiki 내부 링크를 점검하는 구조도](assets/vault-structure.svg)

위 그림은 실제 Obsidian 그래프 뷰 대신, 이 vault가 돌아가는 메커니즘(raw→wiki 변환, query/lint가 wiki를 다루는 방식)을 도식화한 것입니다.

## 폴더 구조

```
raw/              원본 자료 — 읽기만, 수정하지 않음
wiki/
  Source/         논문·블로그·뉴스·강의 등, 1건당 1페이지
  Concept/        기술/이론 개념
  Model/          구체적 모델
  Person/         연구자·인플루언서
  Company/        회사·기관
  Note/           직접 쓴 생각·질문·아이디어
  Home.md         진입점
  Index.md        전체 페이지 타입별 색인
schema.md         페이지 템플릿 + Ingest/Query/Lint 작업 규칙
commands/         /wiki-ingest, /wiki-query, /wiki-lint, /ai-readiness-cartography 슬래시 커맨드
.claude/skills/   wiki-ingest 프로젝트 스킬
.claude-plugin/   second-brain-wiki 팀 플러그인 (마켓플레이스 정의 포함)
```

## 사용 방법

1. `raw/`에 원본 자료를 넣습니다.
2. Claude Code에게 "ingest 해줘" 또는 `/wiki-ingest`라고 요청하면 `wiki/`에 Source 페이지와 관련 Concept/Model/Person/Company 페이지가 생성·갱신됩니다.
3. 질문이 있으면 "~에 대해 알려줘" 또는 `/wiki-query`로 물어보면 `wiki/`(필요시 `raw/`)를 검색해 답합니다.
4. 가끔 "lint 해줘" 또는 `/wiki-lint`로 끊긴 링크·고아 페이지·중복 페이지를 점검합니다.
5. 전체 커버리지를 보고 싶으면 `/ai-readiness-cartography`로 스텁/고립 페이지와 아직 반영되지 않은 raw 자료를 지도화합니다.

## 참고한 것

- Andrej Karpathy가 제안한 "LLM Wiki" 패턴 — 원본을 쌓아두는 `raw/`와 에이전트가 다듬는 지식베이스 `wiki/`를 분리하는 아이디어. (`raw/second-brain-youtube/에이전틱엔지니어링/ep05-카파시-vibe-to-agentic/`에 관련 자료 수록)
- 원본 유튜브 스크립트: [jha0313/second-brain-youtube](https://github.com/jha0313/second-brain-youtube) (`에이전틱엔지니어링`, `클로드코드` 두 시리즈의 `script.md`만 가져옴, 2026-12-10 기준)
