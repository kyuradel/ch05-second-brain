---
type: Source
source_type: lecture
title: 에이전틱 엔지니어링 — 바이브 코딩 그만하고, 진짜 AI 엔지니어링을 시작하세요
url: https://github.com/jha0313/second-brain-youtube/blob/main/에이전틱엔지니어링/ep01-에이전틱엔지니어링/script.md
authors: []
date_published:
date_ingested: 2026-12-10
tags: [agentic-engineering, vibe-coding, second-brain]
---

## Summary
- [[Vibe Coding|바이브 코딩]]("AI야 알아서 해줘")과 [[Agentic Engineering|에이전틱 엔지니어링]]("AI가 잘하도록 환경을 설계")을 대비시키며 시작.
- Meta 엔지니어 [[John Kim]]의 프레임워크를 기반으로 5가지 기둥을 소개: [[Context Engineering]], [[Agentic Verification]], [[Agentic Tooling]], [[Agentic Codebase]], [[Compound Engineering]].
- 프로젝트가 커질수록 바이브 코딩은 선형적/정체되지만 에이전틱 엔지니어링은 복리적으로 생산성이 늘어난다는 게 핵심 주장.
- 바이브 코딩 자체를 부정하지 않음 — 프로토타입/탐색적 코딩엔 적합, 프로덕션/장기 프로젝트엔 에이전틱 엔지니어링이 필요하다는 입장.

## Key Points
- [[Second Brain|세컨드 브레인]]: claude.md, ADR, 코드베이스 가이드, 도메인 용어집 등 영구 지식 베이스를 만들어 AI에게 매번 설명하지 않아도 되게 함.
- [[Agentic Verification|에이전틱 검증]]: 코드를 짜는 것보다 검증하는 게 쉽다는 비대칭성을 활용. [[TDD]] + 타입체크/린터/유닛테스트/통합테스트/AI 자체 리뷰의 다층 방어선, 빠른 피드백 루프가 핵심.
- [[Agentic Tooling|에이전틱 툴링]]: 반복 작업을 AI가 호출 가능한 스크립트/커맨드로 만들어 마찰을 줄임. [[Claude Code]] 커스텀 슬래시 명령어와 [[MCP]]가 대표 사례.
- [[Agentic Codebase|에이전틱 코드베이스]]: 명확한 네이밍, 일관된 패턴, 모듈화로 AI가 필요한 파일만 정확히 찾아 작업하게 함.
- [[Compound Engineering|컴파운드 엔지니어링]]: 네 기둥이 결합하면 단순 합산이 아니라 복리 효과가 난다.

## Related
- [[Agentic Engineering]]
- [[Vibe Coding]]
- [[Context Engineering]]
- [[Second Brain]]
- [[Agentic Verification]]
- [[TDD]]
- [[Agentic Tooling]]
- [[MCP]]
- [[Agentic Codebase]]
- [[Compound Engineering]]
- [[Claude Code]]
- [[John Kim]]
