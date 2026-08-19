# 도입 절차

새 저장소에 붙이는 방법.

## 1. 파일 복사

```
.github/workflows/work-item.yml
.github/actions/claude-run/action.yml
docs/work-tracking/CLASSIFY_RULES.md
docs/work-tracking/AUTOMATION.md
```

`work-items.example.md`는 `docs/work-tracking/work-items.md`로 복사한다.
워크플로가 읽는 파일명은 `work-items.md`다.

## 2. 초안 뽑기

`Actions → Run workflow → action: bootstrap`

저장소를 스캔해서 규칙 1장 초안과 `work-items.md` 초안을 이슈로 만들어준다.
아래 3·4단계를 손으로 하는 것보다 빠르다.

이슈에 담기는 것:

- 저장소 구조 요약과 경로를 그 깊이로 자른 근거
- 규칙 1장 대체 내용 (복사해 붙일 코드블록)
- `work-items.md` 전문 — 기능별 `paths`·첫 커밋·커밋 수·`kind`
- 커버리지 검사 — 어느 카드도 소유하지 않은 경로
- 확인이 필요한 애매한 판단

저장소 파일은 건드리지 않으니 내용을 보고 직접 저장한다.

## 3. 규칙 1장 — 경로 축약

`CLASSIFY_RULES.md` 1장은 NestJS 예시다. 그 저장소 구조로 바꿔야 한다.

기준은 "이 경로가 바뀌면 어떤 기능이 바뀐 것인가"에 답할 수 있는 깊이인가다.
`src/`처럼 얕으면 모든 커밋이 한 카드에 몰리고, `src/domains/x/service/`처럼 깊으면
한 기능이 카드 여러 장으로 쪼개진다.

```
NestJS          src/domains/<x>              src/contexts/<admin|users>/<기능>
Next.js         app/(routes)/<기능>          components/<기능>
React SPA       src/views/<기능>             src/api/<기능>
```

기능이 계층별 디렉터리에 흩어져 있으면(`api/x.ts` · `views/x/` · `types/x`)
파일 이름의 기능 토큰까지 작업 경로에 넣어야 한 카드로 묶인다.

지원 경로도 함께 정한다. 유틸·상수처럼 어느 기능에도 속하지 않는 코드다.
어떤 카드도 소유하지 않은 경로가 지원 경로가 되므로 목록만 적으면 된다.

## 4. 작업 카드 정의

`work-items.md`에 그 저장소의 작업을 적는다. 진행 중과 레거시 두 표로 나뉜다.

레거시 영역을 빠뜨리면 그 경로를 처음 건드릴 때마다 triage로 빠진다.
각 영역의 첫 커밋은 git에서 뽑는다.

```bash
git log --reverse --format='%h %ad' --date=short -- <경로들> | head -1
```

`paths`는 카드끼리 겹치지 않게 둔다. 겹치면 그 경로를 건드리는 커밋이 양쪽에 붙는다.

## 5. GitHub 설정

### 시크릿

| 이름 | 용도 |
|---|---|
| `CLAUDE_CODE_OAUTH_TOKEN` | Claude 인증. 로컬에서 `claude setup-token` |
| `PROJECTS_PAT` | Projects v2 접근. classic PAT (`repo` + `project`) |

기본 `GITHUB_TOKEN`으로는 Projects v2에 접근할 수 없다. 없으면 이슈만 만들고 보드는 건너뛴다.

### 프로젝트 필드

기본 템플릿(`Backlog / Ready / In Progress / In Review / Done`)에 아래를 추가한다.

| 필드 | 타입 | 채우는 주체 |
|---|---|---|
| Status에 `Triage` 옵션 | — | 자동 |
| `First commit` | Date | 자동 (첫 커밋일, 1회) |
| `Last commit` | Date | 자동 (매 커밋 갱신) |
| `Start date` · `Target date` (기본 제공) | Date | 사람 |

기본 제공 `Start date`/`Target date`는 프로젝트 필드가 아니라 이슈 내장 필드라
`updateProjectV2ItemFieldValue`로 쓰이지 않는다. 그래서 별도 필드를 만든다.

### 변수

| 이름 | 값 |
|---|---|
| `PROJECT_NUMBER` | 프로젝트 URL 끝 숫자 |
| `PROJECT_OWNER` | (선택) 조직 프로젝트면 조직명 |
| `WORK_ITEM_DRY_RUN` | 도입 초기에는 `true`. 자동 실행이 실제로 쓰기 전에 판정만 확인 |

## 6. 워크플로 조정

```yaml
push:
  branches: [develop]   # 그 저장소의 개발 브랜치
  paths:                # 소스가 있는 최상위 경로
    - 'src/**'
```

`schedule`의 cron은 UTC다. `'0 0 * * 1'`이 월요일 09:00 KST.

## 7. 초기 등록

`Actions → Run workflow`로 `action: seed`, `dry_run: true`를 먼저 돌려 만들 카드를 확인하고,
문제없으면 `dry_run: false`로 다시 돌린다.

`workflow_dispatch`는 워크플로가 기본 브랜치에 있어야 UI에 나타난다.
머지 전에 검증하려면 변수 `SEED_ON_PUSH=true`를 켜서 푸시로 실행하고, 등록이 끝나면 지운다.

seed는 멱등이고 동기화도 한다. 다시 돌리면 기존 카드의 날짜·라벨·칸반 필드를 현재 상태에 맞춘다.

## 8. 운영

### triage 카드가 생겼을 때

1. 카드 본문의 변경 파일 목록을 본다
2. 붙어야 할 작업 이슈의 마커 `paths`에 그 경로를 추가한다
3. triage 카드를 닫는다

새 작업이라면 `needs-triage` 라벨만 떼고 마커 `paths`를 채우면 그대로 작업 카드가 된다.
한 번 처리하면 그 영역은 이후 자동으로 분류되므로 손이 갈 일이 점점 줄어든다.

### 일정 뷰

Projects에서 `label:feature`로 필터하면 일정 뷰, 필터를 풀면 전체 추적 뷰가 된다.

### 주간 점검

`audit` 잡이 주 1회 footprint creep · 경로 중복 · 사라진 경로 · 방치 카드 ·
쌓인 triage · 오분류 의심 · 완료 후 추가 커밋을 `work-item-audit` 라벨 이슈로 보고한다.
보고만 하고 고치지는 않는다.

## 규칙을 고쳤을 때

규칙 문서를 바꾸면 판정이 달라지므로 dry-run으로 먼저 확인한다.

1. 변수 `WORK_ITEM_DRY_RUN=true`
2. `Run workflow → action: classify`, `dry_run: true`
3. 실행 요약의 커밋별 판정표를 본다

기대치는 `CLASSIFY_RULES.md` 8장에 있다. 불확실 비율이 크게 높으면 규칙보다
카드 커버리지를 먼저 의심한다. 소유되지 않은 경로가 많으면 triage로 몰린다.

## 여러 저장소를 한 보드에서

프론트·백엔드가 나뉘어 있으면 같은 기능이 카드 여러 장으로 쪼개진다.
Projects에 `Feature` 텍스트 필드를 만들고 각 저장소 카드가 같은 값을 쓰게 한 뒤 Group by 하면 한 줄에 모인다.

```
▼ 회원
    [api]  회원/인증          In Progress
    [web]  회원가입 화면       In Review
    [app]  회원가입 플로우     Done
```

로드맵 뷰는 막대에 제목만 보이므로 제목 앞에 저장소 코드를 붙인다.
값은 각 저장소 `work-items.md`에 적어두면 자동으로 채워진다.
조직 프로젝트여야 여러 저장소 이슈를 한 보드에 담을 수 있다.

## 비용

푸시마다 Claude가 돈다. 커밋 수와 diff 크기에 따라 실행 시간이 달라지고,
Claude Max/Pro 구독 토큰을 쓰면 구독 사용량에서 차감된다.

`paths`로 트리거를 좁혀 문서 전용 푸시에서는 돌지 않고, 주간 점검은 주 1회다.
부담되면 `push` 대신 `workflow_dispatch`로만 돌려 수동 분류로 쓸 수도 있다.

## 공개 저장소에서 쓸 때

fork에서 온 PR은 시크릿에 접근할 수 없다. `pull-request` 잡은 같은 저장소의 PR에서만 돌도록
조건이 걸려 있어 fork PR에서는 건너뛴다.
