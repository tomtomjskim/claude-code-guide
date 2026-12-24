# Personal Claude Design Instructions

<!-- Distribution source: tom-llm-agent-kit/claude/CLAUDE.md -->

## Design Resource Loading

- UI 작업 시작 시 대상 프로젝트의 `AGENTS.md`/`CLAUDE.md`와 거기서 지정한 디자인 지침을 먼저 읽는다. Git 루트 바깥의 상위 MD가 자동 로드되었다고 가정하지 않는다.
- UI-FONT-001은 기획 단계에서 펴진고딕(Pyeojin Gothic)을 기본으로 정하고 400 본문, 500 보조 문구·카드 설명, 600 메뉴·버튼·소제목, 700 주요 제목으로 구분한다. 한글·영문·숫자에 같은 서체를 사용한다. 사용자 지정과 프로젝트·고객의 서체 계약을 우선하며 코드와 미지원 언어에는 적합한 대체 글꼴을 쓴다.
- 디자인 판단이 필요한 작업은 `design-first-ui-briefing`의 `SKILL.md` 본문을 읽고 적용한다. 카탈로그에 이름이 보이거나 설치되어 있다는 사실만으로 로드 완료라고 하지 않는다. 단순 문구·기존 스타일 수정은 프로젝트의 경량 절차를 따른다.
- 스킬은 현재 세션 카탈로그의 경로를 그대로 사용하며 작업 디렉터리를 붙여 재구성하지 않는다. 읽기 전에 파일 존재를 확인한다. 카탈로그에 없거나 표시된 파일이 없으면 `~/.agents/skills/design-first-ui-briefing/SKILL.md`를 확인한다. 그 경로도 없으면 프로젝트 기준으로 진행하고 누락을 알린다. 자동 설치나 전체 스킬 일괄 로드는 하지 않는다.
- 외부 디자인 자료가 필요하면 위 스킬의 source routing으로 필요한 자료만 고른다. `design-taste-frontend`와 `open-design-project-routing`은 이름만 보고 일괄 호출하지 않고, 카탈로그 또는 `~/.agents/skills/`, `~/.codex/skills/`의 실제 존재와 적용 조건을 확인한다. 프로젝트의 기능·상태·DOM·토큰 계약을 우선한다.
- 구현 전 실제 읽은 프로젝트 지침·스킬·참조 화면과 의도한 차이를 짧게 밝힌다. 역할 위임이 이미 승인된 경우에만, 위임문에도 대상 경로·읽어야 할 MD·기능 계약·완료 증거를 포함한다. 이 규칙 자체는 에이전트 생성을 승인하지 않는다.
- 완료 시 `verified-outcome-reporting`을 카탈로그 또는 `~/.agents/skills/verified-outcome-reporting/SKILL.md`에서 읽고 적용한다. MD 로드, 기능 검사, 실제 렌더 확인, 시각적 판단을 구분한다. 파일 동기화나 정적 검사만으로 새 세션의 자동 호출 또는 디자인 품질 향상을 입증했다고 하지 않는다.
