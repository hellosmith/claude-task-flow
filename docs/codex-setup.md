# Codex CLI 에서 task-flow 사용하기 (옵션 A — AGENTS.md 포인터)

> 이 문서는 Claude Code 용 task-flow 스킬을 **OpenAI Codex CLI**에서도 동일한 컨벤션으로 사용하기 위한 셋업 가이드입니다.

## 핵심 개념

Codex CLI에는 Claude Code의 `Skill` 도구나 자동 트리거 매칭 메커니즘이 없습니다. 대신:

1. `~/.codex/AGENTS.md` (글로벌) 또는 프로젝트별 `AGENTS.md`가 **항상 컨텍스트로 자동 로드**됨
2. 여기에 **짧은 포인터**만 두고 → Codex가 트리거 발화 인식 시 `Read`로 실제 SKILL.md를 lazy 로드

이 방식이 토큰 비용은 5줄만 항상 차지하고, 실제 본문은 필요할 때만 읽으므로 가장 가볍습니다.

---

## 셋업 (3단계, 약 1분)

### 1. 저장소 클론

```bash
git clone https://github.com/hellosmith/claude-task-flow.git ~/.task-flow
```

> 이미 클론되어 있으면 `cd ~/.task-flow && git pull`

### 2. Codex 글로벌 AGENTS.md 생성

```bash
mkdir -p ~/.codex
cat > ~/.codex/AGENTS.md <<'EOF'
# Codex Global Instructions

## Task Plan Management

When the user asks to manage development task plans, load and follow the conventions in:

- `~/.task-flow/skills/task-flow/SKILL.md` — add / recall / start / done / list
- `~/.task-flow/skills/task-runner/SKILL.md` — autonomous backlog implementation loop

### Triggers (read the skill files when any of these match)

**Korean**
- "작업 추가", "이거 작업으로 추가해줘", "플랜에 저장"
- "관련 작업 있나", "이전 플랜 찾아줘"
- "{id} 작업 시작", "{id} 끝났어"
- "작업 현황", "지금 뭐 남았어"
- "backlog 다 처리해줘", "전부 구현해줘"

**English**
- "task add", "save this plan"
- "task recall", "find related task"
- "task start", "task done"
- "task list", "task status"
- "task run", "process backlog"

### Convention

- Task plans live at `<project_root>/docs/tasks/{backlog,in-progress,done}/`
- Each task is one MD file with frontmatter (id, status, priority, tags, related_files)
- Filename: `YYYYMMDD-{kebab-slug}.md`
- Status transitions = file moves between subfolders
- Folder auto-bootstraps on first `task add` if missing

### Boundaries

- Never auto-commit. After file moves, leave `git status` for user.
- Never auto-merge to main / never run `git push origin :main` style force pushes.
- Detect human-only checklist items (검수, 발급, 콘솔에서, OAuth 연동 등) → escalate.
EOF
```

> 기존 `~/.codex/AGENTS.md`가 있다면 위 내용을 **append**(>>)하세요.

### 3. 검증

새 Codex 세션을 시작하고 발화:

```
"이거 작업으로 추가해줘: 테스트 항목"
```

기대 동작:
1. Codex가 AGENTS.md의 트리거 인식
2. `~/.task-flow/skills/task-flow/SKILL.md` 읽기
3. 현재 프로젝트의 `docs/tasks/{backlog,in-progress,done}/` 자동 생성 (없으면)
4. `docs/tasks/backlog/YYYYMMDD-test-item.md` 생성 + frontmatter 채워짐
5. 결과 보고

위처럼 동작하면 셋업 성공.

---

## 셋업 후 파일 구조

```
~/.task-flow/                          # 스킬 본문 저장소 (git clone)
├── skills/
│   ├── task-flow/SKILL.md
│   └── task-runner/SKILL.md
└── docs/codex-setup.md                # 이 문서

~/.codex/
├── AGENTS.md                          # Codex 글로벌 지시문 (포인터)
└── ... (기타 Codex 설정)

<project_root>/docs/tasks/             # 첫 task add 시 자동 생성
├── README.md
├── backlog/
├── in-progress/
└── done/
```

---

## 유지보수

### 스킬 본문 업데이트
```bash
cd ~/.task-flow && git pull
```
→ Claude Code 플러그인과 별개로 Codex도 최신 SKILL.md 사용.

### AGENTS.md 수정
직접 편집 또는 위 셋업 명령 재실행 (overwrite).

### 트리거 추가
새 트리거 패턴이 필요하면 `~/.codex/AGENTS.md`의 Triggers 섹션에 추가.

---

## Claude Code와의 차이

| 항목 | Claude Code | Codex CLI (옵션 A) |
|---|---|---|
| 스킬 호출 | `Skill` 툴 자동 매칭 | AGENTS.md 지시문 → `Read` |
| 트리거 인식 | description의 키워드로 lazy 로드 | AGENTS.md의 키워드 패턴 |
| 토큰 비용 | 거의 0 (스킬 호출 전엔 미로드) | AGENTS.md 분량(~50줄)이 매 턴 |
| 정확도 | 매우 높음 (전용 매칭 엔진) | 높음 (LLM이 직접 매칭) |
| 본문 갱신 | 플러그인 update | `git pull` |
| 공유 폴더 | `docs/tasks/` 동일 | `docs/tasks/` 동일 |

같은 `docs/tasks/` 컨벤션을 공유하므로 **한 프로젝트에서 두 도구를 번갈아 사용**해도 일관됩니다.

---

## 트러블슈팅

### "스킬을 찾지 못한다"
- `ls ~/.task-flow/skills/task-flow/SKILL.md` 로 파일 존재 확인
- `cat ~/.codex/AGENTS.md` 가 정상 출력되는지 확인
- Codex CLI 재시작

### "AGENTS.md를 읽지 않는다"
- Codex CLI 버전 확인. `AGENTS.md` 자동 로드는 비교적 최근 기능
- 프로젝트별 AGENTS.md 가 글로벌을 덮어쓰는지 확인: `cat ./AGENTS.md`

### "트리거가 작동 안 함"
- 정확한 트리거 키워드 사용 ("작업 추가" 같은 명확한 표현 권장)
- 모호하면 직접 지시: "SKILL.md 읽고 task add 동작 수행해줘"

---

## 다른 옵션이 필요할 때

- 항상 활성 상태가 필요하면 → **옵션 B** (AGENTS.md에 SKILL.md 본문 임베드)
- 다른 MCP 호환 에이전트도 함께 → **옵션 C** (MCP 서버로 패키징)
- 단순 CLI로 → **옵션 D** (Bash 래퍼)

자세한 비교는 메인 README.md 참조.
