---
name: wiki-ingest
description: raw/ 폴더의 원본 자료를 읽어 wiki/ 세컨드 브레인에 반영한다. "ingest 해줘", "/wiki-ingest", "이 자료 wiki에 반영해줘", "이 에피소드/글 넣어줘"처럼 요청할 때, 또는 raw/에 새 파일이 생겼는데 아직 wiki에 반영 안 된 것으로 보일 때 반드시 이 스킬을 사용한다.
---

# Wiki Ingest

이 vault는 Karpathy의 "LLM Wiki" 패턴을 쓴다: `raw/`에 원본을 쌓고, `wiki/`는 에이전트가 계속 다듬는 지식베이스다. 이 스킬은 `schema.md`에 정의된 **Ingest** 작업을 수행한다.

## 하기 전에

**항상 먼저 vault 루트의 `schema.md`를 읽어라** — 특히 "페이지 공통 규칙", "Source/Concept 템플릿", "Ingest" 섹션. 이 스킬은 그 규칙의 실행 절차일 뿐이고, 규칙 자체의 소스는 schema.md다. schema.md가 바뀌면 이 스킬의 동작도 자동으로 거기에 맞춰져야 하므로, 아래 절차를 schema.md와 다른 내용으로 고치지 말 것.

## 대상 파일 정하기

- 인자로 구체적인 파일 경로가 주어졌으면 그걸 그대로 쓴다.
- 인자로 에피소드명/키워드 정도만 주어졌으면 (예: "ep02", "핵심개념5가지"), `raw/` 아래에서 이름이 일치하는 파일을 찾는다.
- 인자가 없으면: `raw/`의 전체 파일 목록과 `wiki/Index.md`의 Source 섹션을 비교해서 아직 Source 페이지가 없는 raw 파일을 찾는다. 하나뿐이면 바로 진행하고, 여럿이면 사용자에게 어느 걸 먼저 할지 물어본다 — schema.md가 "ingest당 5~15페이지"로 분량을 제한하고 있으므로 여러 자료를 한 번에 몰아서 처리하지 않는다.

## 수행 절차

schema.md의 Ingest 섹션을 그대로 따른다:
1. 대상 raw 파일을 읽는다.
2. `wiki/Source/`에 Source 페이지를 만든다 (schema.md의 Source 템플릿: Summary + Key Points + Related).
3. 등장하는 Person/Company/Model/Concept마다 `wiki/<Type>/`에 기존 페이지가 있는지 확인한다 — 있으면 새 정보를 반영해 업데이트하고, 없으면 schema.md의 템플릿대로 새로 만든다. 이미 있는 페이지와 자연스럽게 연결되도록 `[[Page Name]]` 링크를 적극적으로 쓴다.
4. 새로 만든 페이지는 전부 `wiki/Index.md`의 해당 타입 섹션에 추가한다 — 빠짐없이.
5. 새로 만든 Concept/Model이 이 vault에서 중요도가 높다고 판단되면 `wiki/Home.md`에도 링크를 추가할지 검토한다.
6. 한 번의 ingest에서 다루는 페이지 수는 보통 5~15개로 제한한다. 대상 자료가 그보다 훨씬 많은 개념을 담고 있으면, 가장 비중 있는 것 위주로 추리고 나머지는 다음 ingest로 넘긴다.

## 끝나면

무엇을 만들고/고쳤는지 타입별로 간단히 요약해서 보고한다 (예: "Source 1개, Concept 4개, Person 1개"). 생성한 페이지 전체 내용을 다시 출력하지 않는다.
