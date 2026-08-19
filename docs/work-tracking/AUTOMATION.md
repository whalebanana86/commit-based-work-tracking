# 커밋 기반 작업 추적 (Commit-based Work Tracking)

커밋을 작업 단위로 묶어 GitHub Issue 카드로 만들고, Projects 칸반에 진행 상태와 날짜를 유지한다.
`docs/work-tracking/` 의 일회성 분석을 **푸시마다 Claude 가 자동으로** 수행하는 구성이다.

개발자는 커밋만 하면 되고, 카드·날짜·상태는 자동으로 따라온다.

> 이름은 표시용이다. 라벨 `work-item` 과 이슈 본문의 마커 키 `<!-- work-item ... -->` 는
> 카드 식별에 쓰이므로 바꾸지 않는다. 바꾸면 기존 카드를 인식하지 못한다.

## 구조

```
push(develop)
     │
     ▼
work-item.yml ─ Claude Code CLI (헤드리스)
     │
     ├─ CLASSIFY_RULES.md 를 읽고
     ├─ git log / git show          ← 커밋 직접 조회
     ├─ gh issue list/create/edit   ← 카드 직접 반영
     └─ gh api graphql              ← 칸반 Status 직접 변경
                  │
                  ▼
        Issue(label: work-item)
              ▲
              └── 본문 끝 마커가 상태를 보관 (별도 상태 파일 없음)

PR(develop→main)   열림 → In Review / 머지 → Done + 이슈 close
매주 월요일         전체 카드 paths 점검 → 보고 이슈
```

**판정 로직은 코드가 아니라 문서다.** 전문은 [`CLASSIFY_RULES.md`](CLASSIFY_RULES.md) 에 있고,
워크플로는 "그 문서를 읽고 수행하라"고 지시할 뿐이다. 규칙을 바꾸려면 그 문서를 고친다.

**`anthropics/claude-code-action` 은 쓰지 않는다.** 그 액션은 지원 이벤트가 정해져 있어
`push` 에서 `Unsupported event type: push` 로 실패한다. 대신 Claude Code CLI 를 헤드리스(`claude -p`)로
직접 돌린다 — 이벤트 제약이 없고, 어떤 플래그로 도는지가 워크플로에 그대로 드러난다.

## 상태를 어디에 두는가

리포에 상태 파일을 커밋하지 않는다. 커밋하면 푸시 루프가 생기고 브랜치마다 상태가 갈린다.
**작업 = Issue** 이고, Issue 본문 끝의 마커가 곧 상태다.

```html
<!-- work-item {"v":1,"ref":"W-13","paths":["src/domains/membership"],"commits":10,"last":"122e661 2026-08-07","shas":["e26762d"]} -->
```

매 실행 시 `label:work-item` 이슈를 전부 읽어 이 마커를 복원한다 = **이전 Context**.
`paths` 를 손으로 고치면 다음 실행부터 바로 반영된다.

## 설정

### 1. 토큰 2개

`Settings → Secrets and variables → Actions → Secrets`

| 이름 | 용도 | 비고 |
|---|---|---|
| `CLAUDE_CODE_OAUTH_TOKEN` | Claude 인증 | `ai-fix.yml` 과 같은 토큰. 이미 있으면 재사용 |
| `PROJECTS_PAT` | Projects v2 접근 | classic PAT(`repo` + `project`). **기본 `GITHUB_TOKEN` 으로는 Projects v2 에 접근이 안 된다** |

`PROJECTS_PAT` 이 없으면 `GITHUB_TOKEN` 으로 폴백해 이슈는 만들지만 **보드 반영은 실패한다.**

### 2. 프로젝트 준비

GitHub 기본 템플릿(`Backlog / Ready / In Progress / In Review / Done`)에
**`Triage` 옵션 하나만 추가**하면 된다.

| Status | 누가 옮기나 | 의미 |
|---|---|---|
| **Triage** | 자동 (신규 추가 필요) | 커밋을 어느 작업에 붙일지 판정 실패 — 사람 확인 대기 |
| Backlog / Ready | 사람 | 자동화가 건드리지 않음 |
| **In Progress** | 자동 | 이 작업에 커밋이 들어오는 중 |
| **In Review** | 자동 | develop→main PR이 열림 |
| **Done** | 자동 | PR 머지 완료 (이슈도 close) |

`Triage` 는 `Backlog` 와 방향이 반대다. Backlog 는 "아직 시작 안 한 일",
Triage 는 "코드는 이미 들어왔는데 소속을 모르는 일"이다.

옵션 이름이 다르면 워크플로 `env` 의 `STATUS_*` 를 맞춘다.

### 2-1. 날짜 필드 (선택)

프로젝트에 date 타입 필드 **2개를 직접 추가**하면 보드에서 진행 상황이 한눈에 보인다.

`Project settings → Fields → +` 에서 Date 타입으로 만든다.

| 필드 | 누가 채우나 |
|---|---|
| `First commit` (직접 추가) | 자동 — 첫 커밋일. **비어 있을 때만** 채우고 이후엔 안 건드림 |
| `Last commit` (직접 추가) | 자동 — 커밋이 붙을 때마다 갱신 |
| `Start date` (기본 제공) | **사람** — 자동화는 쓰지 않는다 |
| `Target date` (기본 제공) | **사람** — 자동화는 쓰지 않는다 |

**기본 제공 `Start date`/`Target date` 를 쓰지 않는 이유는 두 가지다.**

첫째, 그 둘은 프로젝트 필드가 아니라 **이슈에 내장된 필드**라(설정 화면에서 `Issue field` 배지)
`updateProjectV2ItemFieldValue` 로 쓰이지 않는다. 실측으로 확인됐다 — `W-06`(#35) 카드는
`started` 가 기록되고 본문 표에도 찍혔는데 이슈 패널에 `Start date` 가 나타나지 않았고,
프로젝트 소유 필드로 만든 `Last commit` 은 정상 표시됐다.

둘째, `Target date` 는 *목표 완료일*이라 *마지막 커밋일*과 의미가 다르다.
자동으로 덮어쓰면 사람이 세운 목표일이 커밋마다 사라진다.

필드 이름은 `시작일`·`최초 커밋일` / `최종 커밋일` 로 지어도 인식한다.
필드가 없으면 그냥 건너뛴다. 날짜의 원본은 이슈 본문의 「진행 상태」 표와 마커다.

### 3. 변수

`Settings → Secrets and variables → Actions → Variables`

| 이름 | 값 | 필수 |
|---|---|---|
| `PROJECT_NUMBER` | 프로젝트 URL 끝 숫자 (`/projects/7` → `7`) | ✅ 없으면 이슈만 만들고 보드는 건너뜀 |
| `PROJECT_OWNER` | 프로젝트 소유자. 기본값은 리포 owner | 조직 프로젝트면 필요 |
| `WORK_ITEM_DRY_RUN` | `true` 면 push/PR/주간 실행도 판정만 하고 아무것도 만들지 않는다 | **도입 초기 필수.** 검증 후 삭제 |
| `SEED_ON_PUSH` | `true` 면 푸시에서도 `seed` 잡이 돈다 | main 머지 전 브랜치 검증용 임시 게이트. 등록 후 삭제 |
| `SEED_SCOPE` | `active`(기본) 또는 `all`. 푸시로 seed 를 돌릴 때 범위 지정 | `SEED_ON_PUSH` 를 쓸 때만 |

### 4. 초기 등록

**seed 를 먼저 돌리고 classify 를 켜야 한다.** 카드가 0장인 상태로 분류가 먼저 돌면
자동 생성 카드와 triage 가 쏟아진다(실측: 100커밋당 신규 10 + 불확실 37).
같은 푸시에서 둘 다 도는 경우를 위해 `classify` 에 `needs: [seed]` 를 걸어 순서를 강제했다.

**정석 — main 머지 후 수동 실행**

`Actions → work-item → Run workflow`

1. `action: seed`, `dry_run: true` — 만들 카드 목록을 요약에서 확인
2. 문제없으면 `dry_run: false` 로 재실행

`workflow_dispatch` 는 워크플로가 기본 브랜치(main)에 있어야 UI 에 나타난다.

**main 머지 전에 브랜치에서 검증하려면**

저장소 변수로 임시 게이트를 연다. 순서를 지켜야 한다.

1. `WORK_ITEM_DRY_RUN=true` 등록 ← **이걸 먼저 하지 않으면 다음 푸시가 곧바로 실제 반영된다**
2. `SEED_ON_PUSH=true`, 필요하면 `SEED_SCOPE=all` 등록
3. 아무 커밋이나 푸시 → `seed` → `classify` 순으로 dry-run, 요약 확인
4. `WORK_ITEM_DRY_RUN` 을 `false` 로 (또는 삭제) → 다시 푸시하면 실제 카드 생성
5. 등록이 끝나면 `SEED_ON_PUSH` 삭제

`seed_scope` 는 [`work-items.md`](work-items.md) 의 두 표에 대응한다.

| 범위 | 최근 100건 실측 불확실 |
|---|---:|
| `active` — 진행 중 작업만 | 27% |
| `all` — 레거시 영역 포함 | **4%** |

`active` 로 시작하면 약관·이벤트·파일·펫 등 레거시 영역을 처음 건드릴 때마다 triage 카드가 하나씩 생긴다.
한 번씩 정리하면 끝이지만 초기 소음이 부담되면 `all` 을 쓴다.

## 일정에 보일 카드 고르기

배포·공통코드·배치 인프라는 일정 항목이 아니라 다른 일에 딸려오는 것이라,
카드는 만들되 로드맵에서는 빠져야 한다. 카드마다 `feature` / `infra` 라벨이 붙는다.

판정 기준은 **카드 경로 아래 `*.controller.ts` 유무**다. 노출된 API가 있으면 일정에 오를 산출물로 본다.

| kind | 예 (NestJS 백엔드 적용 사례) |
|---|---|
| `infra` | 배포 파이프라인 · 공통 배치 인프라 · 알림 · 공통 코드 개선 · 시스템 헬스체크 |
| `feature` | 멤버십 결제 · 리워드 · 약관 · 회원/인증 등 나머지 |

Projects 에서 **`label:feature` 로 필터**하면 일정 뷰가 되고, 전체를 보면 추적 뷰가 된다.

자동 판정이 어긋나는 카드는 `work-items.md` 의 `kind` 열에 직접 적으면 그 값이 우선한다
(`시스템 헬스체크` 는 컨트롤러가 있지만 `infra` 로 지정).

## 자동 반영 + 주간 점검

Claude 가 이슈 생성·`paths` 수정·칸반 이동을 **직접 수행한다.** 사람 승인 단계가 없다.

그 대가로 오판정이 누적될 수 있어, 매주 월요일 09:00 KST 에 `audit` 잡이 전체 카드를 점검한다.

| 점검 항목 | 왜 |
|---|---|
| footprint creep | `common/i18n` 처럼 모두가 건드리는 경로가 특정 카드에 들어가면 무관한 커밋을 계속 흡수한다 |
| 경로 중복 | 두 카드가 같은 경로를 소유하면 커밋이 양쪽에 붙는다 |
| 존재하지 않는 경로 | 리네임·삭제로 사라진 `paths` 항목 |
| 방치된 카드 | 30일 이상 커밋 없는 열린 카드 |
| 쌓인 triage | 7일 넘게 열려 있는 `needs-triage` |
| 오분류 의심 | 최근 30커밋 중 붙은 카드와 변경 내용이 어긋나는 건 |
| 완료 후 추가 커밋 | 완료 처리된 카드에 계속 커밋이 붙는 것 — 재개 또는 분리 검토 |

결과는 `work-item-audit` 라벨 이슈에 보고된다. **점검은 고치지 않고 보고만 한다** —
자동 반영이 쌓인 결과를 사람이 판단하는 자리인데 여기서까지 자동으로 고치면 점검의 의미가 없다.

## 이 구조의 트레이드오프

전면 AI를 택하면서 잃은 것과 얻은 것이 분명하다. 문제가 생기면 여기부터 의심한다.

**잃은 것**

- **재현성** — 같은 푸시를 재실행하면 다른 카드에 붙을 수 있다. 마커의 `paths` 가 상태를 고정하지만
  판정 자체는 실행마다 흔들릴 수 있다.
- **오프라인 검증** — 규칙을 바꿔도 커밋 100건 리플레이로 즉시 검증할 수단이 없다.
  규칙 문서의 「8. 판정 품질 기준」이 그 자리를 대신하는 참조점이다.
- **비용 예측** — 푸시마다 모델이 돈다.

**얻은 것**

- 경로만으로 판단할 수 없는 건도 커밋 메시지·코드를 읽고 판단한다
  (`f2f1063` cron-env 처럼 설정 파일만 바뀐 커밋 등).
- 카드 제목·설명이 기계적이지 않다.
- 한 커밋에 별개 작업이 섞였을 때 제안이 아니라 **실제로 쪼갤 수 있다**
  (`7934444` = 탈퇴 + 배치 인프라 + 본인인증).

## 규칙이 왜 그렇게 생겼나

`CLASSIFY_RULES.md` 의 규칙들은 커밋 100건 리플레이로 다듬은 것이다. 핵심만 옮기면:

**경로가 메시지보다 정확하다.** `domains/reward`(1,400줄)와 `common/batch`(8파일)는
커밋 메시지에 **한 번도 언급되지 않은 채** 다른 작업 커밋에 얹혀 들어왔다.
"신규 디렉터리 = 새 작업" 규칙이 아니면 영영 못 잡는다.

**동점은 불확실이 아니다.** 교집합 동점을 불확실로 처리했더니 멤버십 커밋 대부분이
`domains/membership` 과 `contexts/users/membership` 을 함께 건드려 불확실 52%가 나왔다.
여러 작업에 걸친 커밋은 실제로 여러 작업에 속한다.

**흡수는 말단 이름이 같을 때만.** 기능은 `domains/membership` → `users/membership` →
`admin/membership` 으로 자란다. 흡수하지 않으면 카드가 4장으로 쪼개진다.
반대로 아무 신규 경로나 흡수시키면 `멤버십 구현` 커밋이 reward 를 건드렸다는 이유로
membership 전체가 리워드 카드에 빨려 들어간다.

**paths 를 자동으로 넓히지 않는다.** 커밋이 닿은 경로를 전부 흡수시키면
`common/i18n`·`common/utils` 가 끼어들어 footprint creep 이 생긴다.

## 운영

### triage 카드가 생겼을 때

1. 카드 본문의 변경 파일 목록을 본다
2. 붙어야 할 작업 이슈의 마커 `paths` 에 해당 경로를 추가한다
3. triage 카드를 닫는다 → 다음부터 자동 매칭

새 작업이라면 triage 카드에서 `needs-triage` 라벨만 떼고 마커 `paths` 를 채우면 그대로 작업 카드가 된다.

### Done 처리

**커밋만으로는 완료를 판정할 수 없다.** 약관(W-02)은 "완료" 이후 2주간 결함 수정이 이어졌다.
그래서 Done 은 추론하지 않고 **develop → main PR 머지**라는 명시적 신호에서만 전환한다.

**완료된 카드는 자동으로 되살아나지 않는다.** 같은 경로에 커밋이 들어와도 상태는 그대로 두고
`완료 후 추가 커밋` 코멘트만 남긴다. 사람이 찍은 완료를 자동화가 뒤집으면 일정 뷰가 흔들리기 때문이다.

날짜·커밋 수 같은 사실값은 계속 갱신되고, 새 카드도 만들지 않는다(닫힌 카드도 매칭 대상에는 포함).
정말 재개해야 하면 사람이 카드를 다시 열거나 새 카드를 만든다.
`audit` 잡이 주 1회 「완료 후 계속 커밋이 들어오는 카드」를 보고한다.

### 안전 경계

| 항목 | 값 |
|---|---|
| 허용 도구 | `Read,Grep,Glob,Bash`. `Edit,Write,NotebookEdit` 는 `--disallowedTools` 로 차단 |
| 소스 무변경 검사 | 실행 후 `git status --porcelain` 이 비어 있지 않으면 **잡 실패**. 권한 플래그 해석에 기대지 않는 결정적 방어 |
| CLI 버전 | `@anthropic-ai/claude-code@2.1.228` 고정 (`claude-run` 액션의 `cli_version` 입력) |
| 실행 상한 | 잡 `timeout-minutes` (classify 25분 / seed·audit 20분 / PR 15분). CLI 에 `--max-turns` 가 없어 타임아웃으로 대체 |
| 실행당 새 카드 / triage | 각 10건 상한 (규칙 6장) |
| 동시 실행 | `concurrency` 로 브랜치당 1개 |
| 커밋 범위 | `before..after`. force-push·브랜치 신규 생성 시 최근 30건 폴백 |
| dry-run | 수동 실행 시 기본 `true`. 자동 실행(push/PR/주간)은 기본 `false` — 도입 초기에는 저장소 변수 `WORK_ITEM_DRY_RUN=true` 로 막아둔다 |
| 트리거 경로 | `paths` 허용목록. `src/**`·`test/**`·`.github/**`·`docs/work-tracking/**`·`package.json`·Docker 파일만 워크플로를 깨운다 |
| 추적 대상 없는 커밋 | 규칙 2장 3번에 따라 **noise**. triage 카드를 만들지 않는다 |
| Projects 미설정 | `PROJECTS_PAT` 이 없으면 `HAS_PROJECT_PAT=false` 로 칸반 단계를 건너뛴다. 기본 `GITHUB_TOKEN` 으로 시도하면 `INSUFFICIENT_SCOPES` 로 실패한다 |

워크플로는 리포에 커밋하지 않으므로 푸시 루프가 없고, 실패해도 배포에 영향이 없다.

## 한계

- **문서·설정만 바꾼 커밋은 판단이 어렵다.** 매칭 신호에서 `docs/`·`reference/`·`*.md` 를 빼기 때문이다.
  `reference/feature/current_task.md` 는 거의 모든 커밋에 딸려오므로, 포함하면 모든 커밋이 모든 작업에 걸린다.
  그래서 이런 커밋은 규칙 2장 3번에 따라 **noise** 로 빠진다(triage 카드를 만들지 않는다).
  일반 문서만 바뀐 푸시는 `paths` 허용목록에서 빠져 워크플로가 아예 깨지 않는다.
  단 `docs/work-tracking/**` 는 규칙·시드 데이터라 예외로 트리거된다 — 규칙을 고치고도
  재실행이 안 되던 문제가 있었다.
- **경로가 같고 목적이 다른 작업은 구분이 약하다.** 사용자 출석(W-07)과 관리자 이벤트(L-03)가
  `src/domains/event` 를 공유하는 것이 그 예다.
- **큰 머지 푸시**에서는 전체 diff를 다 읽을 수 없어 `--stat` 위주로 판단한다(규칙 6장).

## 파일

| 파일 | 역할 |
|---|---|
| `.github/workflows/work-item.yml` | 트리거 4종 (push / PR / 주간 / 수동). 각 잡은 짧은 지시문뿐 |
| `.github/actions/claude-run/action.yml` | Claude CLI 헤드리스 실행 + 소스 무변경 검사 공통 스텝 |
| `docs/work-tracking/CLASSIFY_RULES.md` | **판정 규칙 전문 = 실질 구현체** |
| `docs/work-tracking/work-items.md` | 초기 카드 seed 데이터 + 이슈 본문 형식 |
| `docs/work-tracking/README.md` | 폴더 인덱스 · 시작 가이드 |
