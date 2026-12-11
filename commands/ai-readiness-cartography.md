---
description: wiki/ 지식 커버리지 지도를 만든다 — 스텁 페이지, 연결 부족 개념, 아직 wiki에 반영되지 않은 raw 자료를 찾아 리포트한다
allowed-tools: Read, Glob, Grep, Write
---

목표: 이 second-brain vault에 AI 엔지니어링 지식이 얼마나 체계적으로 매핑되어 있는지 "지도"로 리포트한다. `/wiki-lint`는 링크 무결성(끊긴 링크·고아 페이지)을 보는 반면, 이 커맨드는 **콘텐츠의 깊이와 커버리지**를 본다. 페이지를 자동으로 고치지 않는다 — 리포트만 한다.

## 절차

1. `schema.md`를 읽어 페이지 타입과 템플릿을 확인한다 (없으면 이 vault가 해당 패턴을 쓰지 않는다는 뜻이니 사용자에게 알리고 중단한다).
2. `wiki/Concept/`, `wiki/Model/`, `wiki/Person/`, `wiki/Company/`의 모든 페이지를 읽고 각각을 분류한다:
   - **스텁**: Definition이 1~2문장 이하이거나 `## Related`가 비어있는 페이지
   - **고립**: Related 링크가 1개 이하인 페이지
   - **충실**: Definition이 충분하고 Related로 2개 이상 연결된 페이지
3. `raw/`를 훑어, `wiki/Index.md`의 Source 섹션에 대응하는 페이지가 아직 없는 원본(= 미반영 자료)을 찾는다.
4. `wiki/Source/` 각 페이지의 Key Points에서 언급되지만 아직 Concept/Model/Person/Company 페이지로 만들어지지 않은 용어가 있으면 "언급되었지만 페이지 없음"으로 기록한다.
5. 위 네 가지를 정리해 보고한다:
   - 타입별 페이지 수, 스텁/고립 비율
   - 우선 보강이 필요한 페이지 Top N (연결 중요도는 높은데 스텁/고립인 것 우선)
   - 아직 반영되지 않은 raw 자료 목록
   - 언급되었지만 페이지가 없는 용어 목록

## 끝나면

리포트를 간결하게 채팅에 출력한다. 저장해두면 유용할 것 같으면 `wiki/Note/AI Readiness Cartography.md`로 저장할지 사용자에게 물어본다 (기본은 저장하지 않음). 후속 조치가 필요하면 `/wiki-ingest`로 이어가도록 안내한다.
