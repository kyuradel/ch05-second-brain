# CLAUDE.md

이 폴더는 Obsidian vault이자 "세컨드 브레인" 위키입니다 (Karpathy의 LLM Wiki 패턴 기반).

- `raw/`: 원본 자료 — 수정하지 않음
- `wiki/`: 에이전트가 만들고 계속 유지하는 지식베이스
- `schema.md`: 페이지 타입·템플릿, ingest/query/lint 작업 규칙 — 이 폴더에서 작업할 때 먼저 참고할 것

사용자가 "ingest/query/lint 해줘"라고 요청하면 `schema.md`의 해당 Operations 섹션을 따른다.
