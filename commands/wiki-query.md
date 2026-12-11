---
description: wiki/와 raw/를 검색해 질문에 답한다 (schema.md의 Query 작업)
argument-hint: [질문]
allowed-tools: Read, Glob, Grep
---

질문: $ARGUMENTS

프로젝트 루트의 `schema.md`를 읽어라 (없으면 이 vault가 해당 패턴을 쓰지 않는다는 뜻이니 사용자에게 알리고 중단한다). "Query" 섹션을 그대로 따른다:

1. 먼저 `wiki/`를 검색해서 답한다.
2. 정확한 숫자·인용문 등 세부 사항이 필요한 질문은 해당 wiki 페이지가 가리키는 `raw/` 원본까지 확인한 뒤 답한다 — wiki 요약만으로는 부정확할 수 있다.
3. wiki에도 raw에도 없는 내용이면, 그렇게 솔직히 답한다 (추측하지 않는다).

답변에는 근거가 된 wiki 페이지를 `[[Page Name]]` 형태로 함께 표시한다.
