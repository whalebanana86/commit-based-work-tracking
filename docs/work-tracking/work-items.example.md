# 초기 작업 카드 (seed) — 예시

> ⚠️ **이 파일은 예시다.** `work-items.md` 로 복사한 뒤 자기 저장소의 작업으로 바꿔 쓴다.
> 워크플로가 읽는 파일명은 `docs/work-tracking/work-items.md` 다.
>
> 아래 내용은 실제 NestJS 백엔드 저장소(커밋 263건)에 적용했던 22장의 카드 정의다.
> 형식과 채우는 방법을 보는 용도로 남겨뒀다.

`work-item.yml` 의 `seed` 잡이 이 표를 읽어 GitHub Issue + 칸반 카드를 만든다.
이미 같은 `ref` 의 카드가 있으면 건너뛴다(멱등).

최근 커밋 100건(2026-07-14 ~ 08-07)을 전수 분류해 뽑은 목록이다.

- `seed_scope: active` — **진행 중** 표만 등록
- `seed_scope: all` — 진행 중 + **레거시** 표까지 등록

`paths` 는 서로 겹치지 않게 둔다. 겹치면 그 경로를 건드리는 커밋이 두 카드에 모두 연결된다.

`kind` 는 일정에 보일 카드인지 구분한다(규칙 0장). 비워두면 컨트롤러 유무로 자동 판정되고,
여기에 적으면 그 값이 우선한다. `L-17 시스템 헬스체크`는 컨트롤러가 있지만 일정 항목이 아니라
`infra` 로 지정했다.

---

## 진행 중 (active)

| ref | kind | 제목 | paths | 최초 커밋 | 메모 |
|---|---|---|---|---|---|
| `W-13` | `feature` | 멤버십/구독 결제 (Toss) | `src/domains/membership`<br>`src/domains/payment`<br>`src/contexts/users/membership`<br>`src/contexts/admin/membership` | `e26762d` 2026-08-04 | 현재 진행 중. 08-07 기준 관리자 멤버십/결제 관리까지 구현됨 |
| `W-06` | `feature` | 리워드 엔진 & 리워드 현황 | `src/domains/reward`<br>`src/contexts/admin/reward` | `0265cae` 2026-07-22 | 커밋 메시지에 "리워드" 언급 없이 이벤트 커밋에 얹혀 생성된 도메인 |
| `W-07` | `feature` | 사용자 출석/이벤트 참여 API | `src/domains/event`<br>`src/contexts/users/attendance`<br>`src/contexts/users/event` | `d1ae0e4` 2026-07-23 | `src/domains/event` 는 L-03(관리자 이벤트)과 성격이 겹친다. 양쪽에 걸친 커밋은 두 카드에 모두 연결된다 |
| `W-14` | `feature` | 관리자 계정 관리 | `src/contexts/admin/user` | `f05ae83` 2026-08-06 | 비밀번호 변경 API → 휴대폰 번호 추가 순으로 진행 중 |
| `W-18` | `infra` | 공통 배치 인프라 | `src/common/batch` | `7934444` 2026-08-04 | 탈퇴 커밋에 얹혀 들어온 기반. withdraw-purge / membership-expire 배치가 모두 이 위에 올라탄다 |

## 레거시 (all)

분석 창(100건) 이전부터 존재하던 영역. 등록하지 않으면 처음 건드릴 때마다 triage 카드가 생긴다
(최근 100건 기준 불확실 27% → 4% 차이).

대부분 "완료" 상태지만 결함 수정이 계속 들어오므로 카드는 열어둔다.

「최초 커밋」은 그 경로를 처음 건드린 커밋을 git 에서 뽑은 값이다
(`git log --reverse --format='%h %ad' --date=short -- <경로들> | head -1`).
분석 창(100건) 이전이라 대부분 2026-04~06 이다.

| ref | kind | 제목 | paths | 최초 커밋 |
|---|---|---|---|---|
| `L-01` | `infra` | 배포 파이프라인 (CI/CD) | `.github` | `f6bfbea` 2026-04-01 |
| `L-02` | `feature` | 약관(Terms) 관리 | `src/domains/terms`<br>`src/contexts/admin/terms`<br>`src/contexts/users/terms` | `9778957` 2026-04-10 |
| `L-03` | `feature` | 관리자 이벤트/템플릿 관리 | `src/contexts/admin/event` | `07b1256` 2026-05-29 |
| `L-04` | `feature` | 파일 저장소/업로드 | `src/domains/file`<br>`src/contexts/file`<br>`src/common/infra` | `f6bfbea` 2026-04-01 |
| `L-05` | `feature` | KCP 본인인증 | `src/domains/identity-verification`<br>`src/contexts/identity-verification` | `c6aa598` 2026-07-07 |
| `L-06` | `feature` | 회원/인증 (가입·탈퇴·로그인) | `src/domains/users`<br>`src/domains/auth`<br>`src/domains/session`<br>`src/contexts/users/auth`<br>`src/contexts/users/member-user` | `f6bfbea` 2026-04-01 |
| `L-07` | `feature` | 공통코드/공통 셀렉트 | `src/domains/common-code`<br>`src/contexts/admin/common-code`<br>`src/contexts/admin/common-select`<br>`src/contexts/users/common-code` | `e95c413` 2026-04-29 |
| `L-08` | `feature` | 펫/품종 관리 | `src/domains/pet`<br>`src/contexts/users/pet`<br>`src/contexts/admin/pet` | `a995f7c` 2026-05-28 |
| `L-09` | `feature` | 게시판/1:1문의 | `src/domains/board`<br>`src/contexts/admin/board`<br>`src/contexts/users/board` | `75ece0d` 2026-06-09 |
| `L-10` | `feature` | 앱 버전 관리 | `src/domains/system`<br>`src/contexts/admin/system` | `2b40c49` 2026-04-17 |
| `L-12` | `feature` | 권한 관리 (RBAC) | `src/domains/rbac`<br>`src/contexts/admin/rbac` | `f6bfbea` 2026-04-01 |
| `L-13` | `feature` | 계정 / 관리자 인증 | `src/domains/account`<br>`src/contexts/admin/auth` | `f6bfbea` 2026-04-01 |
| `L-14` | `feature` | 정책 / 사이트 설정 | `src/domains/policy`<br>`src/contexts/admin/site-setting` | `f6bfbea` 2026-04-01 |
| `L-15` | `infra` | 알림 | `src/domains/notification` | `ff9c1e7` 2026-06-26 |
| `L-16` | `feature` | 사진촬영 이벤트 | `src/contexts/users/photo-event` | `d4f97f8` 2026-07-27 |
| `L-17` | `infra` | 시스템 헬스체크 | `src/contexts/system` | `f6bfbea` 2026-04-01 |
| `L-11` | `infra` | 공통 코드 개선 | **(없음 — 비워둔다)** | — |

`L-11` 은 `paths` 를 **비워서** 만든다. 규칙 3-4 전용 카드다 —
유틸·i18n·상수처럼 도구성 공통 코드만 바꾼 커밋이 여기로 온다.
`paths` 를 채우면 `common/i18n` 을 건드리는 모든 기능 커밋이 이 카드에 붙어버린다(최근 100건 중 31회).
`started`/`last`/`commits` 는 실제 커밋이 연결될 때 채워진다.

---

## 등록되는 Issue 형태

```markdown
## 멤버십/구독 결제 (Toss)

커밋이 develop에 푸시될 때 자동 분류로 생성/갱신되는 작업 카드입니다.

### 추적 경로
- `src/domains/membership`
- `src/domains/payment`
- `src/contexts/users/membership`
- `src/contexts/admin/membership`

> 이 경로에 닿는 커밋은 자동으로 이 작업에 연결됩니다.
> 경로를 고치려면 아래 마커의 `paths` 를 직접 수정하세요 — 다음 실행부터 반영됩니다.

> 현재 진행 중. 08-07 기준 관리자 멤버십/결제 관리까지 구현됨.

### 진행 상태

| 항목 | 값 |
| --- | --- |
| 시작 | `e26762d` 2026-08-04 |
| 최종 커밋 | — |
| 누적 커밋 | 0건 |

### 커밋 이력

<!-- work-item {"v":1,"ref":"W-13","paths":["src/domains/membership","src/domains/payment","src/contexts/users/membership","src/contexts/admin/membership"],"kind":"feature","commits":0,"started":"e26762d 2026-08-04","last":null,"shas":[]} -->
```

제목은 **작업명만** 쓴다 — `W-13` 같은 접두어를 붙이지 않는다.
`ref` 는 마커 안에만 두는 내부 식별자이고, seed 는 제목이 아니라 마커의 `ref` 로 기존 카드를 찾는다.

라벨은 `work-item` + `feature`(또는 `infra`), Status 는 `In Progress`.

`started` 에는 위 표의 「최초 커밋」 값을 그대로 넣는다. `last` 는 실제 커밋이 붙을 때 채워진다.
마커는 HTML 주석이라 화면에 보이지 않으므로, 같은 값을 「진행 상태」 표로도 남긴다.
