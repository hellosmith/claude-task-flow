---
name: task-flow
description: |
  Use when the user wants to manage development task plans stored as markdown files
  under <project_root>/docs/tasks/{backlog,in-progress,done}/. Each task is a single
  MD file with frontmatter (id, status, priority, tags, related_files). Status
  transitions = file moves between subfolders.

  TRIGGER PATTERNS (Korean & English):
    add     → "작업 플랜 추가", "이거 플랜으로 저장", "task add", "save this plan"
    recall  → "관련 작업 있나", "이전 플랜 찾아줘", "task recall", "find related task"
    start   → "{id} 작업 시작", "이거 시작", "task start"
    done    → "{id} 끝났어", "완료 처리", "task done"
    list    → "작업 현황", "지금 뭐 남았어", "task list", "task status"

  When the user describes a piece of work that should be remembered for later
  (e.g., "이건 나중에 처리하자", "추후 작업으로"), proactively suggest using `add`.
---

# task-flow Skill

작업 플랜을 MD 파일로 관리하는 워크플로우 스킬. 5가지 동작을 제공한다.

## 폴더 컨벤션 (불변)

```
<project_root>/docs/tasks/
├── backlog/      # 시작 전
├── in-progress/  # 진행 중
└── done/         # 완료
```

- 프로젝트 루트는 현재 작업 디렉토리에서 가까운 git root를 기준으로 한다.
- 폴더가 없으면 `add` 동작 시 자동 생성한다 (`mkdir -p`).
- 자세한 컨벤션은 `<project_root>/docs/tasks/README.md` 참조 (없으면 같이 생성 권장).

## Frontmatter 스키마 (모든 task 파일 공통)

```yaml
---
id: kebab-case-slug
title: 사람이 읽는 제목
status: backlog | in-progress | done
priority: P0 | P1 | P2
tags: [tag1, tag2]
related_files:
  - src/path/to/file.ts
related_tasks: []
created_at: YYYY-MM-DD
updated_at: YYYY-MM-DD
estimate: 4h            # 선택
---
```

파일명: `YYYYMMDD-{id}.md` (날짜는 생성일, 이동해도 불변)

---

## 동작 1: `add` (새 플랜 작성)

### 트리거
"이거 작업으로 추가해줘", "플랜에 저장해줘", "task add ..." 등.

### 절차
1. 사용자 메시지에서 다음을 추출 (부족하면 AskUserQuestion):
   - title (필수)
   - 후보 priority (현재 대화의 긴급도로 추정. 명시 없으면 P1 기본)
   - 후보 tags (도메인 키워드 추출)
   - related_files (대화에서 언급된 파일 경로)
2. id = title을 lowercase + 한글→영어 의역 + kebab-case로 변환
3. 파일명 = `$(date +%Y%m%d)-{id}.md`
4. 충돌 검사: `docs/tasks/**/{id}.md` 가 이미 존재하면 → 사용자에게 update / 새 id로 / cancel 중 선택
5. `Write` 도구로 backlog/{filename} 생성. 본문은 다음 템플릿:

```markdown
---
id: {id}
title: {title}
status: backlog
priority: {priority}
tags: {tags}
related_files: {related_files}
related_tasks: []
created_at: {today}
updated_at: {today}
---

# {title}

## 배경
{대화에서 추출한 컨텍스트 또는 사용자가 제공한 설명}

## 목표
TBD

## 작업 항목
- [ ] TBD

## 검증 방법
TBD

## 참고 / 링크
```

6. 생성된 파일 경로를 사용자에게 보고. "보강할 섹션이 있으면 알려달라"고 한 줄 추가.

### 예시
```
사용자: "webhook 멱등성 보강하는 거 작업으로 추가해줘. message.ts랑 webhook 라우트 봐야 해"
스킬:
  → docs/tasks/backlog/20260509-webhook-idempotency.md 생성
    related_files: src/lib/message.ts, src/app/api/webhook/order_created/route.ts
    tags: [webhook, idempotency, reliability]
    priority: P1
```

---

## 동작 2: `recall` (관련 플랜 검색)

### 트리거
"전에 적어둔 거 있나", "이 코드 관련 작업 있어?", "task recall {keyword|filepath}".

### 절차
1. 입력 추출: 키워드(여러 개 가능) 또는 파일 경로
2. `docs/tasks/**/*.md` 전체 스캔 (Glob → Read frontmatter)
3. 매칭 점수 계산:
   - frontmatter `tags` 매치: +3
   - frontmatter `related_files` 매치: +5 (가장 강한 신호)
   - frontmatter `title` 키워드 포함: +2
   - 본문 키워드 포함: +1
4. status 가중치: in-progress ×1.5, backlog ×1.2, done ×0.8
5. 상위 5개를 다음 형식으로 반환:

```
## 관련 작업 후보 (3건)

1. [in-progress] solapi-kakao-alimtalk (P1) — score 9
   docs/tasks/in-progress/20260509-solapi-kakao-alimtalk.md
   매칭: related_files(src/lib/message.ts), tags(message,solapi)

2. [backlog] webhook-idempotency (P1) — score 5
   ...
```

6. 사용자가 "1번 보여줘"라고 하면 Read로 해당 파일 출력.

### 예시
```
사용자: "src/lib/message.ts 관련 작업 있나?"
스킬: → solapi-kakao-alimtalk task가 매칭 (related_files 직접 일치)
```

---

## 동작 3: `start` (backlog → in-progress)

### 트리거
"{id} 작업 시작", "이거 시작", "task start {id}".

### 절차
1. id 추출 (부분 매칭 허용). 사용자가 막연하게 "그 작업"이라고 하면 직전 대화에서 언급된 task id 추론, 모호하면 후보 목록 제시.
2. `docs/tasks/backlog/*-{id}.md` 검색.
   - 0건: 에러 + 후보 제안
   - 2건 이상: 사용자 선택
3. 단일 매칭이면:
   - `git mv docs/tasks/backlog/{file} docs/tasks/in-progress/{file}` (Bash)
   - 이동된 파일의 frontmatter 업데이트 (Edit):
     - `status: in-progress`
     - `updated_at: {today}`
4. 결과 보고: 새 경로 + git status 한 줄

### 폴백
git이 추적하지 않는 파일이면 `git mv` 대신 `mv` 사용 (rename 추적 안 됨, 경고 출력).

---

## 동작 4: `done` (in-progress → done)

### 트리거
"{id} 끝났어", "{id} 완료", "task done {id}".

### 절차
1. id 추출, `docs/tasks/in-progress/*-{id}.md` 검색 (start와 동일 매칭)
2. 사용자에게 회고 한 줄 요청 (생략 가능):
   - "이 작업 회고를 한 줄 남기시겠어요? 없으면 'skip'"
3. `git mv` 로 done/으로 이동
4. frontmatter 업데이트:
   - `status: done`
   - `updated_at: {today}`
5. 회고가 있으면 본문 끝에 추가:
   ```markdown

   ## Closing note ({today})
   {회고 한 줄}
   ```

---

## 동작 5: `list` (현황 대시보드)

### 트리거
"작업 현황", "지금 뭐 남았어", "task list".

### 절차
1. 세 폴더 스캔 + 모든 frontmatter 파싱
2. 다음 마크다운 표 형식으로 출력:

```markdown
## 작업 현황 ({today})

### 진행 중 ({count})
| id | priority | 시작 후 경과 | tags |
|----|----------|--------------|------|
| solapi-kakao-alimtalk | P1 | 3일 | solapi,kakao |

### 대기 ({count})
| id | priority | 생성 후 경과 | tags |
|----|----------|--------------|------|
| webhook-idempotency | P1 | 1일 | webhook |

### 최근 완료 (직전 7일, {count})
| id | 완료일 | tags |
|----|--------|------|
| ... |
```

3. **정렬 우선순위**: priority(P0>P1>P2) → updated_at desc.
4. backlog가 10개 초과 시 "대기가 많습니다. 정리하시겠어요?" 한 줄 안내 (선택).

---

## 공통 규칙

- **git 안전**: 파일 이동은 `git mv` 우선. git이 추적 안 하는 파일이면 일반 `mv` + 경고.
- **커밋 자동 X**: 스킬은 절대 자동 커밋하지 않는다. 사용자가 명시적으로 요청해야 함.
- **에러 처리**: 폴더가 없으면 자동 `mkdir -p`. 단, 프로젝트 루트가 git repo가 아니면 사용자에게 확인.
- **언어**: 사용자가 한국어로 말하면 응답도 한국어로. 영어면 영어로.
- **id 추론**: 같은 세션 내 직전 대화에서 언급된 task id를 우선 후보로 사용.

## Anti-patterns (하지 말 것)

- frontmatter 없이 파일을 만들지 않는다. 항상 스키마 준수.
- backlog → done 직행 같은 단축은 금지. 반드시 in-progress 경유 (1초라도).
- 사용자 동의 없이 done 폴더의 파일을 삭제하거나 아카이브하지 않는다.
- "task" 키워드가 없는 일반 대화에 끼어들지 않는다. 명확한 트리거에만 반응.

## 폴더 부트스트랩

`docs/tasks/`가 없는 프로젝트에서 처음 호출되면:

1. `mkdir -p docs/tasks/{backlog,in-progress,done}`
2. `docs/tasks/in-progress/.gitkeep`, `done/.gitkeep` 생성
3. `docs/tasks/README.md`가 없으면 다음 핵심 컨벤션을 담은 README 생성 (사용자에게 먼저 물어볼 것)
4. 그 후 본 동작 진행.
