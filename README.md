# 커밋 기반 작업 추적 (Commit-based Work Tracking)

커밋을 작업 단위로 묶어 GitHub Issue로 만들고, Projects 칸반에 상태와 날짜를 유지한다.
개발자는 커밋만 하면 카드·시작일·최종 커밋일·상태가 따라온다.

![Projects 로드맵](docs/images/roadmap.png)

저장소가 달라도 같은 기능이면 한 줄에 모인다. 제목 앞 `[web]`이 어느 저장소에서 온 카드인지 알려준다.

판정과 반영은 GitHub Actions 위에서 **Claude Code**가 한다. 쓰려면 Claude 인증 토큰이 있어야 한다.

## 문제

커밋 이력만 봐서는 지금 무슨 작업이 어디까지 갔는지 알 수가 없었다.
저장소 하나의 커밋 100건을 손으로 훑으면서 이유가 몇 가지 보였다.

메시지가 작업을 설명하지 않는다. `.`, `필요없음`, `- 빌드용` 같은 커밋이 6건 있었고
diff를 열기 전에는 뭘 한 건지 알 수 없었다.

더 곤란한 건 메시지에 아예 안 나오는 작업이었다. 리워드 도메인 1,400줄이
"이벤트관리 api 구현" 커밋 안에 들어 있었고, 이후 모든 배치가 올라타게 될
공통 배치 프레임워크는 "회원 탈퇴" 커밋에 얹혀 있었다.

커밋과 작업이 1:1도 아니었다. CI/CD 안정화 하나가 커밋 17건인 반면,
한 커밋에 별개 작업 세 개가 섞인 것도 있었다.

## 해결

**경로로 판정한다.** 커밋이 건드린 파일을 작업 경로로 축약하고, 카드가 소유한 `paths`와 교집합을 본다.

```
src/domains/membership/service/membership.service.ts  →  src/domains/membership
src/contexts/admin/membership/controller/*.ts         →  src/contexts/admin/membership
```

메시지는 카드 이름 지을 때만 쓴다. 위에서 본 대로 판정 근거로 삼기엔 신뢰할 수 없다.

**상태는 Issue 안에 둔다.** 저장소에 상태 파일을 커밋하면 푸시 루프가 생기고 브랜치마다 갈린다.
작업 = Issue이고, 본문 끝 HTML 주석이 상태다.

```html
<!-- work-item {"v":1,"ref":"W-13","paths":["src/domains/membership"],
     "kind":"feature","feature":"멤버십","target":"앱","commits":9,
     "started":"e26762d 2026-08-04","last":"122e661 2026-08-07"} -->
```

매 실행마다 `label:work-item` 이슈를 읽어 이 마커를 복원한다. `paths`를 손으로 고치면 다음 실행부터 반영된다.

![작업 카드](docs/images/work-item-issue.png)

주석은 화면에 보이지 않으니 같은 값을 본문 표로도 남긴다.
오른쪽 `First commit`·`Last commit`·`Feature`·`Target`은 Projects 필드로 함께 채워진다.

**규칙은 코드가 아니라 문서다.** `docs/work-tracking/CLASSIFY_RULES.md`가 구현체고,
워크플로의 각 잡은 Claude Code CLI에게 그 문서를 읽고 수행하라고 지시할 뿐이다.
규칙을 바꾸려면 문서를 고친다.

## 결과

커밋 100건을 리플레이하며 규칙을 두 번 크게 고쳤다.

| | 연결 | 새 작업 | 불확실 | noise |
|---|---:|---:|---:|---:|
| 1차 | 43 | 10 | 52 | 6 |
| 2차 | 63 | 4 | 27 | 6 |
| 3차 | 89 | 1 | 4 | 6 |

1차에서는 교집합 동점을 불확실로 처리했다. 그랬더니 멤버십 커밋 대부분이
`domains/membership`과 `contexts/users/membership`을 함께 건드려 절반이 미분류로 빠졌다.
여러 작업에 걸친 커밋은 실제로 여러 작업에 속하니 전부 연결하도록 바꿨다.

2차에서는 신규 경로를 아무 카드나 흡수하게 뒀다가, reward를 건드렸다는 이유로
`멤버십 구현` 커밋의 membership·payment가 통째로 리워드 카드에 빨려 들어갔다.
말단 이름이 같을 때만 흡수하도록 좁혔다.

규칙을 순수 함수로 떼어 API 호출 없이 리플레이할 수 있게 만들어둔 게 컸다.
세 판을 몇 초 만에 돌려볼 수 있어서 가능했다.

앞에서 말한 "메시지에 안 나오는 작업"도 규칙이 잡아냈다.
스토리지 커밋에 묻혀 있던 사진촬영 이벤트 도메인을 새 작업으로 분리했고, 손으로 분석한 결과와 같았다.

운영에 넣고 나서 정리된 것들:

- 시작일·최종 커밋일·커밋 수는 git에서 조회한 값이라 매 실행마다 다시 계산한다.
  목표 완료일은 사람 영역이라 자동화가 건드리지 않는다.
- 완료 처리된 카드에 커밋이 들어와도 상태를 되돌리지 않고 코멘트만 남긴다.
  완료 후 재개가 드물지 않아서(약관 2주, 파일 저장소 6회) 매번 되살리면 일정 뷰가 흔들렸다.
- 카드마다 `feature`/`infra` 라벨이 붙는다. 배포·공통코드·배치 인프라는 커밋을 계속 받되 로드맵에서는 빠진다.
- `common/i18n`처럼 커밋 대부분에 딸려오는 경로는 어느 카드도 소유하지 못하게 막았다.
  한 번 들어가면 그 카드가 무관한 커밋을 계속 흡수한다.

실행 결과는 Actions 요약에 남는다. 아래는 카드 5장을 새로 만들고 기존 22장을 동기화한 seed 실행이다.

![seed 실행 요약](docs/images/seed-summary.png)

## 구조

```
.github/
  workflows/work-item.yml          잡 5종 — 각 잡은 짧은 지시문뿐
  actions/claude-run/action.yml    Claude CLI 헤드리스 실행 + 소스 무변경 검사
docs/work-tracking/
  CLASSIFY_RULES.md                판정 규칙 = 실질 구현체
  AUTOMATION.md                    설정·운영
  work-items.example.md            작업 카드 정의 예시
```

| 잡 | 트리거 | 하는 일 |
|---|---|---|
| classify | push | 커밋 분류 → 카드 연결/생성 → `In Progress` |
| pull-request | PR → main | 열림 `In Review` / 머지 `Done` + 이슈 close |
| audit | 주 1회 | footprint creep · 경로 중복 · 방치 카드 · 오분류 의심 점검 |
| seed | 수동 | 초기 카드 등록 및 동기화 |
| bootstrap | 수동 | 저장소를 스캔해 규칙·카드 초안을 이슈로 생성 |

허용 도구는 `Read,Grep,Glob,Bash`뿐이라 파일을 고칠 수 없고, 실행 후 working tree가 더러우면 잡이 실패한다.
실행당 새 카드·triage는 각 10건까지, 잡마다 타임아웃이 걸려 있다.

## 필요한 것

| | |
|---|---|
| Claude Code | **필수.** 워크플로가 CLI를 헤드리스로 돌린다. Max/Pro 구독 또는 API 키 |
| `CLAUDE_CODE_OAUTH_TOKEN` | 구독을 쓸 경우. 로컬에서 `claude setup-token` |
| `PROJECTS_PAT` | Projects v2 접근용 PAT (`repo` + `project`). 없으면 이슈만 만들고 칸반은 건너뛴다 |
| GitHub Projects | 조직 프로젝트여야 여러 저장소를 한 보드에 담을 수 있다 |

Claude 없이는 동작하지 않는다. 규칙이 문서로만 있고 그 문서를 읽고 수행하는 게 Claude라서,
빼면 남는 게 워크플로 껍데기뿐이다.

## 도입

[`INSTALL.md`](INSTALL.md) 참조. `bootstrap` 잡을 돌리면 규칙 초안과 카드 초안을 이슈로 뽑아준다.

저장소마다 새로 써야 하는 건 규칙 1장(경로 축약)과 `work-items.md` 두 곳이고, 나머지는 그대로 쓴다.

## 비용

푸시마다 Claude가 돈다. `paths`로 트리거를 좁혀 문서 전용 푸시에서는 돌지 않고, 잡마다 타임아웃이 있다.
부담되면 `push` 대신 수동 실행으로만 쓸 수도 있다.

공개 저장소에서 fork PR은 시크릿에 접근할 수 없어 `pull-request` 잡이 조용히 건너뛴다.

## 기술

GitHub Actions · Claude Code CLI (headless) · GitHub REST / GraphQL (Projects v2) · gh CLI

`anthropics/claude-code-action`은 지원 이벤트가 정해져 있어 `push`에서 `Unsupported event type: push`로 죽는다.
CLI를 직접 헤드리스로 돌려 이벤트 제약을 없앴다.

Projects v2는 GraphQL 전용이라 기본 `GITHUB_TOKEN`으로 접근할 수 없다. `project` 스코프 PAT가 필요하고,
없으면 칸반 단계를 건너뛰고 이슈만 다룬다.

## 라이선스

MIT. 가져다 쓰든 고쳐 쓰든 자유롭게 하시면 된다. 출처 표기나 연락은 필요 없다.

규칙 문서를 자기 저장소 구조에 맞게 고치는 걸 전제로 만들었으니, 그대로 쓰기보다 필요한 대로 바꿔 쓰는 편이 낫다.
