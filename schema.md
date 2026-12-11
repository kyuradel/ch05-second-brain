---
title: Schema
updated: 2026-12-10
---

# Schema — Second Brain (AI/LLM Research)

이 vault는 Karpathy의 "LLM Wiki" 패턴을 따릅니다: `raw/`에는 원본을 쌓아두고 건드리지 않으며, `wiki/`는 에이전트가 계속 만들고 다듬는 지식베이스입니다. 매번 raw를 다시 읽고 해석하는 대신, wiki에 한 번 정리해둔 것을 재사용합니다.

## 폴더 구조

```
raw/              원본 자료 — 읽기만, 수정하지 않음
wiki/
  Source/         논문·블로그·뉴스·트윗·강의·튜토리얼·코드 예제, 1건당 1페이지
  Concept/        기술/이론 개념 (RLHF, RAG, Transformer, benchmark 이름 등)
  Model/          구체적 모델 (예: GPT-5, Claude Opus 5)
  Person/         연구자, 저자, 인플루언서
  Company/        회사·기관 (예: OpenAI, Anthropic)
  Note/           직접 쓴 생각·질문·아이디어 — Source 없이 독립적으로 존재 가능
  Home.md         진입점, 주요 Concept/Model 링크 모음
  Index.md        전체 페이지를 타입별로 빠짐없이 나열하는 색인
schema.md         이 파일
```

## 페이지 공통 규칙

- 모든 wiki 페이지는 frontmatter를 가진다:
  ```yaml
  ---
  type: Source | Concept | Model | Person | Company | Note
  tags: []
  created: YYYY-MM-DD
  updated: YYYY-MM-DD
  ---
  ```
- 다른 개체/개념을 언급할 때는 항상 `[[Page Name]]` wikilink로 연결한다. 대상 페이지가 없으면 최소 한 줄 정의라도 담아 새로 만든다.
- 페이지 제목과 전문 용어(모델명, 기법명 등)는 원문(영어) 그대로 쓰고, 설명 본문은 한국어로 쓴다.
- "이 페이지를 어디서 언급했는지"는 Obsidian이 backlink 패널로 자동 표시하므로, 수동으로 "Mentioned In" 목록을 유지하지 않는다.

## Source 페이지 템플릿

```markdown
---
type: Source
source_type: paper | blog | news | tweet | lecture | tutorial | code
title:
url:
authors: ["[[Person Name]]"]
date_published:
date_ingested:
tags: []
---

## Summary
- 핵심 요약 3~5줄

## Key Points
-

## My Take
(선택) 내 평가/생각

## Related
- [[Concept X]]
- [[Model Y]]
```

## Concept / Model / Person / Company 페이지 템플릿

```markdown
---
type: Concept
tags: []
created:
updated:
---

## Definition
한두 문단 정의/설명

## Related
- [[...]]
```

## 작업 (Operations)

### Ingest
사용자가 `raw/`에 파일을 넣고 "ingest 해줘"라고 요청하면:
1. 해당 raw 파일을 읽는다.
2. `wiki/Source/`에 Source 페이지를 만든다 (Summary + Key Points).
3. 등장하는 Person/Company/Model/Concept마다 기존 페이지가 있는지 확인 — 있으면 새 정보를 반영해 업데이트, 없으면 새로 만든다.
4. 새로 만든 페이지를 모두 `Index.md`의 해당 타입 섹션에 추가한다 (빠짐없이).
5. 중요한 Concept/Model이면 `Home.md`에도 링크를 추가할지 검토한다 (Home은 전체가 아니라 주요 항목만 추리는 큐레이션 페이지).
6. 한 번의 ingest에서 만들고 고치는 페이지는 보통 5~15개 정도로 — 너무 잘게 쪼개거나 불필요하게 늘리지 않는다.

### Query
사용자가 질문하면:
1. 먼저 `wiki/`를 검색해서 답한다.
2. 정확한 숫자·인용문 등 세부 사항이 필요한 질문은 해당 wiki 페이지가 가리키는 raw 원본까지 확인한 뒤 답한다 — wiki 요약만으로는 부정확할 수 있다.
3. wiki에 없는 내용이면 `raw/`를 직접 검색한다.

### Lint
사용자가 "lint 해줘" / "정리해줘"라고 요청하면:
1. 끊긴 wikilink(존재하지 않는 페이지를 가리키는 `[[...]]`)를 찾아 보고한다.
2. 고아 페이지(어디서도 링크되지 않는 페이지)를 찾아 보고한다.
3. 같은 개체에 대해 중복되거나 서로 모순되는 페이지가 있으면 보고한다.
4. 페이지를 자동으로 삭제·병합하지 않고, 먼저 보고한 뒤 사용자 확인을 받고 진행한다.
