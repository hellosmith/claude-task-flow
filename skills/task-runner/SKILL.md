---
name: task-runner
description: |
  Autonomously process all tasks in <project_root>/docs/tasks/backlog/ end-to-end:
  pick next task by priority → start (move to in-progress) → implement checklist
  items → verify (build + lint + playwright + code-reviewer) → fix on failure →
  loop until checklist clean → mark done → next task. Stops when backlog empty,
  on critical blocker, or on user "stop" command.

  TRIGGER PATTERNS (Korean & English):
    - "backlog 다 처리해줘", "전부 구현해줘"
    - "task run", "task runner start"
    - "boulder 돌려", "backlog 소화"
    - "지금 있는 작업들 다 끝내줘"
  
  Companion to `task-flow` skill. Uses the same docs/tasks/{backlog,in-progress,done}/
  folder convention and frontmatter schema. Calls task-flow `start`/`done` semantics
  internally (file moves + frontmatter updates).
---

# task-runner Skill

Backlog 작업 파일을 우선순위 순으로 **자동으로 구현 → 검증 → 수정 → 완료** 처리하는 루프 스킬.

## 전제

- `task-flow` 스킬이 정의한 `docs/tasks/{backlog,in-progress,done}/` 구조와 frontmatter 스키마를 그대로 따른다.
- 사용자가 backlog에 잘 정리된 task md를 미리 쌓아둔 상태를 가정한다 (체크리스트 + 검증 방법 섹션 포함).
- Auto mode 또는 사용자 명시 트리거 시에만 동작. 일반 대화에서 자동 발동 금지.

## 전체 루프

```
1. preflight()
2. while backlog 폴더에 task가 있고 사용자가 stop하지 않았다면:
     task = pick_next()
     start(task)                         # task-flow start: backlog → in-progress
     iteration = 0
     while not is_complete(task):
       iteration += 1
       if iteration > MAX_ITER: escalate(task, "iteration limit"); break
       
       blockers = detect_human_blockers(task)
       if blockers: escalate(task, "human action required: " + blockers); break
       
       next_step = pick_unchecked_checklist_item(task)
       if next_step is None: break        # all items checked
       
       implement(next_step)               # 코드 변경
       result = verify(task)
       
       if result.ok:
         mark_checked(next_step)
       else:
         fix(result.issues)               # 다시 implement → verify 루프
         continue
     
     if all_checks_pass(task):
       done(task, closing_note)           # task-flow done: in-progress → done
     else:
       leave_in_in_progress(task)         # 사용자 검토 대기
3. summary_report()
```

## 1. Preflight (실행 전 점검)

루프 시작 전 1회 수행. 실패 시 사용자에게 보고하고 중단:

- [ ] git repo 확인 (`git rev-parse --git-dir`)
- [ ] working tree clean 또는 stash 확인 (사용자에게 의향 묻기)
- [ ] `docs/tasks/backlog/` 존재 + 비어있지 않음 확인
- [ ] `package.json`에 `build`, `lint` 스크립트 존재 확인 (없으면 해당 검증 비활성)
- [ ] Playwright MCP 사용 가능 확인 (없으면 UI 검증 단계 비활성)
- [ ] 사용자에게 "총 N개 task 처리 시작합니다 (P0:x, P1:y, P2:z). 진행할까요?" 1회 확인
  - **Auto mode가 활성**이면 이 확인은 생략 가능

## 2. Pick Next Task

backlog 폴더 내 모든 md 파싱 후 정렬:

1. priority `P0` → `P1` → `P2` (없으면 P1로 간주)
2. 같은 우선순위면 `created_at` asc (오래된 것부터)
3. `related_tasks`에 미완료 의존성이 있으면 후순위로 미룬다

## 3. Start (backlog → in-progress)

`task-flow` 스킬의 start 동작과 동일:
- `git mv docs/tasks/backlog/{file} docs/tasks/in-progress/{file}`
- frontmatter `status: in-progress`, `updated_at: today`
- 사용자에게 한 줄 보고: `▶ {id} 시작 (P{n})`

## 4. Detect Human Blockers

다음 중 하나라도 해당하면 task를 스킵하고 사용자에게 escalate:

- frontmatter `requires_human: true`
- 본문에 `## Auto-run blockers` 섹션이 있고 비어있지 않음
- 체크리스트 항목 텍스트가 명백히 외부 작업 (예: 한국어로 "콘솔에서", "발급받기", "검수 신청", "결제하기", "kakao 측", "관리자 휴대폰 인증" 등 키워드)
- 체크리스트 항목이 외부 시스템 자격증명 / 비밀키를 요구

이런 task는 `in-progress/`에 그대로 두고 본문 끝에 다음을 append:

```markdown

## Run blocker (YYYY-MM-DD)
다음 항목은 사람이 직접 처리해야 합니다:
- ...

처리 후 `task run` 다시 호출해주세요.
```

## 5. Pick Next Unchecked Checklist Item

본문에서 가장 먼저 등장하는 `- [ ] ...` 라인을 다음 작업 단위로 선택.

- 들여쓰기된 하위 체크박스가 있으면 위에서부터 처리
- 섹션 헤더(예: `### 1. 재현 / 식별`) 순서를 존중

## 6. Implement (실제 코드 변경)

선택된 checklist item을 자연어 instruction으로 보고, Claude가 직접 다음 도구를 사용해 구현:

- Read / Edit / Write / Bash / Glob / Grep
- 필요 시 task의 `related_files` 우선 참조
- 변경 파일이 많아질 것으로 예상되면 (heuristic: > 5 파일) 사전에 user에게 알리고 진행
- 한 step 내에서 너무 많은 일을 하지 말 것: 1 checklist item = 1 logical change

## 7. Verify (다층 검증)

각 단계가 통과해야 다음 단계로:

### 7.1 빌드/린트 (항상)

```bash
npm run build     # 타임아웃 5분
npm run lint      # 타임아웃 2분
```

실패 시 → 에러 출력을 `fix()` 입력으로 사용.

### 7.2 Playwright (UI tag 매칭 시)

task의 `tags`에 `ui`, `mobile`, `design`, `responsive`, `frontend` 중 하나라도 있으면:

- 개발 서버 띄우기 (`npm run dev`, port 6100, 백그라운드)
- Playwright MCP로 영향 받은 페이지 navigate
- 모바일 viewport 360 / 390 / 430 px + 데스크탑 1280 px에서 스크린샷
- 콘솔 에러 / 가로 스크롤 / 깨진 영역 확인
- 변경 전/후 비교가 필요하면 git stash로 baseline 캡처

### 7.3 code-reviewer 서브에이전트 (큰 변경에만)

다음 조건 중 하나 충족 시 호출:
- 변경된 파일 수 ≥ 5
- 추가/삭제 라인 합 ≥ 200
- task tags에 `security`, `auth`, `payment`, `migration` 포함

호출 방법: `Agent(subagent_type="pr-review-toolkit:code-reviewer", ...)` 또는 `oh-my-claudecode:code-reviewer`

리뷰 결과 `severity: high` 이슈가 있으면 fix 루프로 회귀.

### 7.4 task의 "검증 방법" 섹션 적용

task md의 `## 검증 방법` 섹션을 읽고 가능한 자동화 항목 실행:
- "DB에서 X 확인" → prisma/sql로 쿼리
- "스크린샷 비교" → 위 7.2와 통합
- "콘솔에서 확인" → 사람이 해야 함, 체크박스에서 제외 + 메모

## 8. Fix Loop

verify 실패 시:

1. 실패 결과를 자연어로 정리: "build error: X / lint warning: Y / playwright: console error Z"
2. 동일 task의 implement 단계로 돌아가 fix 시도
3. 같은 종류 에러로 3회 연속 실패 시 → escalate

## 9. Done (in-progress → done)

체크리스트 모두 체크됨 + 모든 verify pass:

- 본문 끝에 자동 closing note:
  ```markdown

  ## Closing note (YYYY-MM-DD)
  자동 처리 완료. 변경된 파일: {N}개, 빌드/린트 통과, {playwright/code-review 통과 여부}.
  ```
- `git mv` → done/
- frontmatter `status: done`, `updated_at: today`
- 사용자에게 한 줄 보고: `✓ {id} 완료`

**커밋은 자동화하지 않음.** task별로 atomic commit이 필요하면 사용자가 직접 또는 `commit` 스킬을 호출하도록 안내.

## 10. Escalate

다음 상황에서 task를 in-progress에 남기고 다음 task로 넘어감:

- iteration 한계 (기본 10) 초과
- human blocker 감지
- 같은 종류 verify 실패 3회 연속

본문 끝에 escalation note 추가:
```markdown

## Escalation note (YYYY-MM-DD)
자동 처리 중단. 사유: {reason}
마지막 시도: {checklist item}
실패 출력 요약: ...
```

## 11. 종료 조건

루프는 다음 중 하나 발생 시 종료:

1. backlog 폴더 비어있음 (정상 종료)
2. 사용자가 "stop", "그만", "중단" 입력
3. preflight 실패
4. 연속 3개 task 모두 escalate (시스템 문제 의심)
5. iteration 누적 > 100 (전체 한계, 무한 루프 방지)

종료 시 summary 보고:

```markdown
## task-runner 결과 (YYYY-MM-DD)
- 처리 시도: N개
- 완료(done): X개
- escalate: Y개
- 남은 backlog: Z개

### 완료
- {id} ({tags})
...

### Escalate (사용자 검토 필요)
- {id}: {reason}
...
```

## 12. 사용자 인터랙션 / 안전장치

- **Stop 시그널**: "stop", "중단", "그만", `Ctrl+C` → 현재 task는 마무리하지 않고 in-progress에 그대로 두고 종료.
- **Skip 시그널**: "skip", "이 task 건너뛰어" → 현재 task escalate 처리 후 다음.
- **Pause 시그널**: "잠깐", "pause" → 현재 verify 단계까지 마무리 후 사용자 입력 대기.
- **위험 동작 가드**:
  - DB migration / drop / production env 만지는 task는 자동 실행 금지 → 무조건 escalate.
  - `prisma migrate deploy`, `git push`, 배포 명령은 자동 실행 금지.
  - 시크릿 파일(`.env`, `*.pem`, credentials.json) 직접 수정 금지 → escalate.

## 13. 출력 디스플레이 가이드

사용자에게는 **task 단위의 큰 흐름**만 보여줘 노이즈 최소화:

```
▶ solapi-kakao-alimtalk 시작 (P1)
  - implement: variables 매핑 추가 ... 완료
  - verify: build OK, lint OK, playwright skip(non-UI), reviewer skip
  - implement: test 케이스 추가 ... 완료
  - verify: ... OK
✓ solapi-kakao-alimtalk 완료

▶ mobile-layout-broken-area 시작 (P1)
  ...
```

내부 reasoning, 큰 diff, 모든 grep 결과는 사용자에게 출력하지 말 것.

## 14. Anti-patterns (하지 말 것)

- backlog가 비어있는데 빈 동작을 하지 말 것 — 즉시 종료 + 안내.
- 한 task에서 다른 task의 파일을 만지지 말 것 — 변경 범위는 task의 `related_files` 또는 본문 언급 파일로 제한.
- 자동으로 git commit / push / merge 하지 말 것.
- prisma schema 변경이 동반된 task에서 자동 migrate 실행 금지 — escalate.
- Playwright 실행 후 dev 서버 정리(kill) 잊지 말 것.
- 사용자가 명시적으로 멈추라고 했는데 "한 task만 더" 진행 금지.

## 15. 환경별 설정 (frontmatter 오버라이드)

task별로 다음 frontmatter 필드를 추가하면 본 스킬이 존중:

```yaml
---
auto_run: false              # 이 task는 task-runner 대상에서 제외
requires_human: true         # human blocker 강제 표기
max_iterations: 5            # 기본 10에서 조정
verify_skip: [playwright]    # 특정 검증 단계 건너뛰기
---
```

## 16. 의사 코드 (요약)

```python
def task_runner():
    if not preflight(): return
    iter_total = 0
    consecutive_escalations = 0
    summary = {"done": [], "escalated": []}
    
    while True:
        if backlog_empty(): break
        if user_stopped(): break
        if consecutive_escalations >= 3: break
        if iter_total >= 100: break
        
        task = pick_next()
        start(task)
        
        try:
            for _ in range(task.max_iter or 10):
                if user_stopped(): raise UserStop
                if all_checked(task) and verify_all(task): break
                
                blockers = detect_blockers(task)
                if blockers: raise HumanBlocker(blockers)
                
                step = next_unchecked(task)
                if step is None: break
                
                implement(step)
                result = verify(task)
                if result.ok:
                    mark_checked(step)
                else:
                    fix(result.issues)  # next iteration retries
                
                iter_total += 1
            
            if all_checked(task) and verify_all(task):
                done(task)
                summary["done"].append(task.id)
                consecutive_escalations = 0
            else:
                escalate(task, "incomplete after max iterations")
                summary["escalated"].append(task.id)
                consecutive_escalations += 1
        
        except HumanBlocker as e:
            escalate(task, f"human required: {e}")
            summary["escalated"].append(task.id)
            consecutive_escalations += 1
        except UserStop:
            break
    
    print_summary(summary)
```

## 17. 첫 실행 권장 흐름

1. 사용자가 task-flow `add`로 backlog 채움
2. `task list`로 우선순위 검토 (skil: task-flow)
3. `task run` 또는 "backlog 다 처리해줘" 발화
4. 본 스킬이 우선순위 순으로 자동 처리, 인간 작업은 escalate
5. 종료 후 summary 확인 → escalated task 별도 처리
