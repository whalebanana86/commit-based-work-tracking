# 도입 절차

새 저장소에 「커밋 기반 작업 추적」을 붙이는 방법.

## 1. 파일 복사

```
.github/workflows/work-item.yml
.github/actions/claude-run/action.yml
docs/work-tracking/CLASSIFY_RULES.md
docs/work-tracking/AUTOMATION.md
```

`work-items.example.md` 는 `docs/work-tracking/work-items.md` 로 복사한다.
워크플로가 읽는 파일명은 `work-items.md` 다.

## 2. 초안을 자동으로 뽑는다 (권장)

`Actions → Run workflow → action: bootstrap`

저장소를 스캔해서 **규칙 1장 초안과 `work-items.md` 초안**을 이슈로 만들어준다.
도입에서 손이 가장 많이 가는 부분이라 여기서 시작하는 편이 빠르다.

이슈에 담기는 것:

- 저장소 구조 요약과 **왜 그 깊이로 잘랐는지**
- 규칙 1장 대체 내용 (복사해서 붙일 수 있는 코드블록)
- `work-items.md` 전문 — 기능별 `paths` · 첫 커밋 · 커밋 수 · `kind` 초안
- 커버리지 검사 — 어느 카드도 소유하지 않은 경로
- 사람이 확인해야 할 애매한 판단

**초안일 뿐이다.** 저장소 파일은 건드리지 않으니 내용을 검토한 뒤 직접 저장한다.
아래 3·4단계는 그 초안을 다듬는 기준이다.

## 3. 규칙 1장 — 경로 축약을 다시 쓴다

**이게 도입에서 가장 중요한 작업이다.** `CLASSIFY_RULES.md` 1장은 NestJS 예시라
그 저장소 구조로 바꿔야 한다.

기준은 하나다 — *이 경로가 바뀌면 어떤 기능이 바뀐 것인가* 에 답할 수 있는 깊이인가.

| | 문제 |
|---|---|
| 너무 얕음 (`src/`) | 모든 커밋이 한 카드에 몰린다 |
| 너무 깊음 (`src/domains/x/service/`) | 한 기능이 카드 여러 장으로 쪼개진다 |

예시:

```
NestJS          src/domains/<x>              src/contexts/<admin|users>/<기능>
Next.js         app/(routes)/<기능>          components/<기능>
React Native    src/screens/<기능>           src/features/<기능>
```

**지원 경로**도 함께 정한다. 유틸·i18n·상수처럼 어느 기능에도 속하지 않는 도구성 코드다.
어떤 카드도 소유하지 않은 경로가 지원 경로가 되므로, 목록만 적어두면 된다.

## 4. 작업 카드를 정의한다

`work-items.md` 에 그 저장소의 작업을 적는다. 두 표로 나뉜다.

| 표 | 무엇 |
|---|---|
| 진행 중 | 지금 손대고 있는 작업 |
| 레거시 | 이전부터 있던 영역. 등록해두지 않으면 처음 건드릴 때마다 triage 로 빠진다 |

레거시를 빠뜨리면 불확실 비율이 크게 오른다(실측 27% vs 4%).
각 영역의 첫 커밋은 git 에서 뽑는다.

```bash
git log --reverse --format='%h %ad' --date=short -- <경로들> | head -1
```

미소유 경로가 남아 있는지 확인하려면 저장소의 전체 작업 경로와 카드가 소유한 경로를 비교한다.

## 5. GitHub 설정

### 시크릿

| 이름 | 용도 |
|---|---|
| `CLAUDE_CODE_OAUTH_TOKEN` | Claude 인증. 로컬에서 `claude setup-token` 으로 발급 |
| `PROJECTS_PAT` | Projects v2 접근. classic PAT (`repo` + `project`) |

**기본 `GITHUB_TOKEN` 으로는 Projects v2 에 접근할 수 없다.** 미설정 시 이슈만 만들고 보드는 건너뛴다.

### 프로젝트

GitHub 기본 템플릿(`Backlog / Ready / In Progress / In Review / Done`)에 아래를 추가한다.

| 필드 | 타입 | 채우는 주체 |
|---|---|---|
| Status 에 `Triage` 옵션 | — | 자동 (분류 실패 카드) |
| `First commit` | Date | 자동 (첫 커밋일, 1회만) |
| `Last commit` | Date | 자동 (매 커밋 갱신) |
| `Start date` · `Target date` (기본 제공) | Date | **사람** — 자동화가 쓰지 않는다 |

기본 제공 `Start date`/`Target date` 는 프로젝트 필드가 아니라 **이슈 내장 필드**라
`updateProjectV2ItemFieldValue` 로 쓰이지 않는다(실측 확인). 그래서 별도 필드를 만든다.

### 변수

| 이름 | 값 |
|---|---|
| `PROJECT_NUMBER` | 프로젝트 URL 끝 숫자 |
| `PROJECT_OWNER` | (선택) 조직 프로젝트면 조직명 |
| `WORK_ITEM_DRY_RUN` | **도입 초기 `true` 권장.** 자동 실행이 실제로 쓰기 전에 판정만 확인 |

## 6. 워크플로 조정

```yaml
push:
  branches: [develop]   # 그 저장소의 개발 브랜치
  paths:                # 소스가 있는 최상위 경로
    - 'src/**'
```

`schedule` 의 cron 은 UTC 기준이다. `'0 0 * * 1'` = 월요일 09:00 KST.

## 7. 초기 등록

`Actions → 커밋 기반 작업 추적 → Run workflow`

1. `action: seed`, `dry_run: true` — 만들 카드 목록을 요약에서 확인
2. 문제없으면 `dry_run: false` 로 재실행

`workflow_dispatch` 는 워크플로가 **기본 브랜치에 있어야** UI 에 나타난다.
머지 전에 검증하려면 저장소 변수 `SEED_ON_PUSH=true` 를 켜서 푸시로 실행한다(등록 후 삭제).

seed 는 멱등이며 동기화도 한다 — 다시 돌리면 기존 카드의 날짜·라벨·칸반 필드를 현재 상태에 맞춘다.

## 8. 운영

### triage 카드가 생겼을 때

1. 카드 본문의 변경 파일 목록을 본다
2. 붙어야 할 작업 이슈의 마커 `paths` 에 그 경로를 추가한다
3. triage 카드를 닫는다 → 다음부터 자동 매칭

새 작업이라면 `needs-triage` 라벨만 떼고 마커 `paths` 를 채우면 그대로 작업 카드가 된다.

**한 번 처리하면 그 영역은 이후 결정적으로 분류된다.** 사람의 판단이 규칙으로 굳는 구조라
운영 부담이 시간이 갈수록 줄어든다.

### 일정 뷰

Projects 에서 `label:feature` 로 필터하면 일정 뷰, 필터를 풀면 전체 추적 뷰가 된다.

### 주간 점검

`audit` 잡이 주 1회 footprint creep · 경로 중복 · 사라진 경로 · 방치 카드 ·
쌓인 triage · 오분류 의심 · 완료 후 추가 커밋을 `work-item-audit` 라벨 이슈로 보고한다.
**보고만 하고 고치지 않는다** — 자동 반영이 쌓인 결과를 사람이 판단하는 자리다.

## 여러 저장소를 한 보드에서 보려면

프론트·백엔드처럼 저장소가 나뉘어 있으면 **같은 기능이 카드 여러 장으로 쪼개진다.**

Projects 에 `기능` 텍스트 필드를 만들고 각 저장소의 카드가 같은 값을 쓰게 한 뒤
Group by 하면 한 줄에 모인다.

```
▼ 회원가입
    [api]  회원/인증          In Progress
    [web]  회원가입 화면       In Review
    [app]  회원가입 플로우     Done
```

값은 각 저장소 `work-items.md` 의 카드 정의에 적어두면 자동으로 채워진다.
조직 프로젝트를 쓰면 여러 저장소 이슈를 한 보드에 담을 수 있다.

## 규칙을 고쳤을 때 확인하는 법

규칙 문서를 바꾸면 판정이 달라진다. 실제 반영 전에 dry-run 으로 확인한다.

1. 저장소 변수 `WORK_ITEM_DRY_RUN=true`
2. `Actions → Run workflow → action: classify`, `dry_run: true`
3. 실행 요약의 커밋별 판정표를 본다 — 커밋 / 판정 / 붙은 카드 / 근거

기대치는 `CLASSIFY_RULES.md` 8장 「판정 품질 기준」에 있다.
불확실 비율이 그보다 크게 높으면 규칙이 아니라 카드 커버리지를 먼저 의심한다
(소유되지 않은 경로가 많으면 triage 로 몰린다).

## 비용

**푸시마다 Claude 가 돈다.** 커밋 수와 diff 크기에 따라 실행 시간이 달라지고,
`Claude Max/Pro` 구독 토큰을 쓰면 구독 사용량에서 차감된다.

- `paths` 로 트리거를 좁혀 문서 전용 푸시에서는 돌지 않게 해둔다
- `schedule`(주간 점검)은 주 1회다
- 잡마다 `timeout-minutes` 가 걸려 있어 폭주하지 않는다

부담되면 `push` 대신 `workflow_dispatch` 로만 돌려 수동 분류로 쓸 수도 있다.

## 공개 저장소에서 쓸 때

fork 에서 온 PR 은 시크릿에 접근할 수 없다. `pull-request` 잡은 **같은 저장소의 PR 에서만** 돌도록
조건이 걸려 있어 fork PR 에서는 조용히 건너뛴다. 실패로 표시되지 않는다.
