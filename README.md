# task-flow

마크다운 파일로 개발 작업 플랜을 관리하는 Claude Code 플러그인. 두 개의 스킬을 묶어 제공합니다.

## 포함된 스킬

### 1. `task-flow` — 작업 플랜 CRUD
`<project_root>/docs/tasks/{backlog,in-progress,done}/` 폴더 컨벤션을 사용하는 5가지 동작:

| 동작 | 한국어 트리거 | 영어 트리거 |
|---|---|---|
| `add` | "이거 작업 플랜에 추가해줘" | task add |
| `recall` | "이 코드 관련 작업 있나" | task recall |
| `start` | "{id} 작업 시작" | task start |
| `done` | "{id} 끝났어" | task done |
| `list` | "지금 작업 현황" | task list |

각 task는 frontmatter(id, status, priority, tags, related_files 등)를 가진 마크다운 파일로 보관됩니다.

### 2. `task-runner` — backlog 자동 소화 루프
`backlog/`의 task를 우선순위 순으로 자동 처리:
1. backlog → in-progress 이동
2. 체크리스트 항목 implement
3. verify (build + lint + playwright + code-reviewer)
4. fix on failure
5. 완료 시 done 으로 이동
6. 다음 task 진행

**안전장치**: human blocker 키워드 자동 감지(검수 신청, 발급 받기, 콘솔에서 등) → escalate. DB migration / git push / .env 수정 등은 자동 실행 금지.

## 설치

### Claude Code 마켓플레이스 등록

```
/plugin marketplace add hellosmith/claude-task-flow
/plugin install task-flow@task-flow
```

### 수동 설치 (대안)

```bash
git clone https://github.com/hellosmith/claude-task-flow.git ~/.claude-task-flow
ln -s ~/.claude-task-flow/skills/task-flow ~/.claude/skills/task-flow
ln -s ~/.claude-task-flow/skills/task-runner ~/.claude/skills/task-runner
```

### OpenAI Codex CLI 에서도 사용

Codex CLI 에서 동일한 컨벤션으로 사용하려면 `~/.codex/AGENTS.md` 에 포인터를 두는 옵션 A 방식이 가장 가볍습니다. 셋업 단계 + 트러블슈팅은 [`docs/codex-setup.md`](./docs/codex-setup.md) 참조.

## 빠른 사용법

```text
사용자: "kakao 알림톡 활성화 작업 추가해줘. message.ts 봐야 해"
Claude: → docs/tasks/backlog/YYYYMMDD-kakao-alimtalk.md 생성

사용자: "지금 작업 현황"
Claude: → 진행 중 / 대기 / 최근 완료 표 출력

사용자: "kakao-alimtalk 작업 시작"
Claude: → backlog → in-progress 이동, frontmatter 갱신

사용자: "backlog 다 처리해줘"
Claude: → task-runner 자동 모드, 각 task 순차 처리 + 검증 루프
```

## 프로젝트 별 설정 (선택)

각 프로젝트의 `CLAUDE.md`에 다음을 추가하면 새 세션마다 컨텍스트가 자동 로드됩니다:

```markdown
## 작업 플랜 관리
개별 작업 단위의 플랜은 `docs/tasks/{backlog,in-progress,done}/`에 MD 파일로 보관한다.
- 작성/검색/이동: `task-flow` 스킬 (add / recall / start / done / list)
- 일괄 자동 실행: `task-runner` 스킬
- 진행 도중 떠오른 작업은 즉시 `task add`로 backlog에 기록할 것.
```

## 폴더 구조 (자동 생성)

첫 `task add` 호출 시 다음을 자동 생성:

```
<project_root>/docs/tasks/
├── README.md          # 컨벤션 문서
├── backlog/           # 시작 전
├── in-progress/       # 진행 중
└── done/              # 완료
```

## 라이선스

MIT
