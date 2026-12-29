# ISS 템플릿 (hub, WBS, summary, steps, comms)

`sr-obsidian:iss` Step 5(파일 생성)에서 사용하는 전체 템플릿.
플레이스홀더(`{NNN}`, `{title}`, `{today}` 등)는 실제 값으로 치환한다.

> **구조 정본은 vault 템플릿이다.** 절 순서와 이름은 vault `_templates/`의 `tpl-issue`, `tpl-incident-step`, `tpl-incident-comm`, `tpl-summary`를 따른다. vault 템플릿이 바뀌면 이 파일도 같이 맞춘다 (knowledge-labs #9122, vault `_templates/CLAUDE.md`의 "템플릿이 구조의 정본").

### step, comms 링크는 경로형

step, comms 파일을 거는 링크는 ISS 폴더부터 씁니다. 표 셀 안이면 파이프를 `\|`로 이스케이프해요.

- step: `[[10-projects/ISS-{NNN}-{slug}/steps/step-{NN}-{step-slug}|step-{NN}]]`
- comms: `[[10-projects/ISS-{NNN}-{slug}/comms/{comm 파일명}|{요약}]]`
- 아카이브된 ISS의 파일은 `10-projects/` 자리에 `40-archives/`를 씁니다.

`steps/`, `comms/`로 시작하는 상대형과 파일명만 쓴 링크는 쓰지 않습니다. 같은 파일명이 다른 ISS에 있으면 그 ISS의 파일로 연결돼요. 규칙 정본은 vault `10-projects/CLAUDE.md`의 "ISS 안의 링크는 경로형"입니다.

### 링크 플레이스홀더 (#8607 D6)

존재하지 않는 노트에 `[[ ]]`를 미리 걸지 않습니다. 그래서 WBS 링크는 파일이 있을 때만 씁니다.

- `{wbs-link}`: WBS 파일(`ISS-{NNN} WBS.md`)이 있으면 `- [[ISS-{NNN} WBS]]`, 없으면 줄째 생략
- `{back-link}`: WBS 파일이 있으면 `← [[ISS-{NNN} WBS]]`, 없으면 허브로 `← [[{허브 파일명}|ISS-{NNN}]]` (허브 basename, 확장자 제외)
- Step 5 신규 생성은 WBS를 같이 만들기 때문에 항상 WBS 쪽 링크를 씁니다.
- 기존 ISS에 summary, step, comms를 덧붙일 때는 `ISS-{NNN} WBS.md`가 실제로 있는지 먼저 확인해요. WBS 없이 운영된 ISS가 있습니다.
- `{alarm-pattern}`: SKILL.md Step 0-1에서 찾은 알람 패턴 ID 리스트(`[PT-01]`), 알람 건이 아니거나 맞는 패턴이 없으면 `[]`
- `{impact-count-section}`: 영향 건수를 적을 때는 아래 "영향 건수 절" 전체, 적을 건수가 없으면 제목까지 생략
- `{related-iss}`: 후속 ISS면 `[ISS-원본]`, 관련 ISS가 여럿이면 `[ISS-a, ISS-b]`, 없으면 `[]` (#8607 D2, D5)

## hub: `ISS-{NNN} {title}.md`

````markdown
---
type: issue
id: ISS-{NNN}
created: {today}
tags: [issue]
status: in-progress   # ready | in-progress | done | cancelled (진행 상태는 step에서 계산)
source: {source}
assignee: SeokRae
due:
effort:
github: SeokRae/knowledge-labs#{gh-issue-번호}
related-ft: {related-ft}
related-iss: {related-iss}
alarm-pattern: {alarm-pattern}
description: {한 줄 설명}
---

# ISS-{NNN} {title}

← [[이슈 트래킹 MOC]]

## 설명

{이슈 배경 및 목적}

## 진행 현황

> 한눈에 보는 요약. **단계 표는 `steps/` frontmatter 기반 자동 갱신**(step 상태나 완료일이 바뀌면 노트 열 때 반영). **안건 표는 수동 갱신**. 결정이 확정되면 옮긴다.

### 단계 진행 (자동)

```dataviewjs
const S = { done: "✅ 완료", "in-progress": "🔄 진행중", ready: "⏳ 대기", cancelled: "⛔ 중단" };
const steps = dv.pages()
  .where(p => p.incident == "ISS-{NNN}" && p.step)
  .sort(p => p.step, 'asc');
// applicable:false 는 미적용, cancelled 는 중단으로 표시 (#8607 D1, 끝나지 않은 step 을 완료로 보이지 않게)
dv.table(
  ["#", "구분", "단계", "상태", "완료일"],
  steps.map(p => [p.step, p.section, p.file.link, String(p.applicable) === "false" ? "➖ 미적용" : (S[p.status] ?? p.status), p["end-date"] ?? "-"])
);
```

### 안건 해결 / 미결 (수동)

> 이슈에서 다루는 안건을 결정 상태별로 정리. 회신이나 결정이 확정되면 ⏳ → ✅ 로 옮긴다. (안건 없으면 섹션 생략 가능)

| 안건 | 상태 | 결론/담당 |
|------|------|-----------|
| {핵심 안건} | ✅ 확정 / ⏳ 미결 | {결론 또는 담당 부서} |

> **다음 액션**: ① {구체적인 다음 액션}

{impact-count-section}

## 체크리스트

{steps 기반 체크리스트}

## 내부 공유

> 실시간 현황 공유용. 사업부와 비기술 담당자 대상. 업데이트 시 날짜 갱신.
> **금지**: 내부 이슈 ID(ISS-번호), 기술 식별자(payauthz ID 등) 직접 노출.

**[{인시던트 유형}] 현황 ({today} 업데이트)**

**현상**
{한두 문장 서술. 코드, ID 없이 현상만}

**원인**
{한두 문장 서술형. 기술 용어는 풀어서}

**영향**
- {필요하면 결제수단, 금액, 가맹점 등}

**처리 결과**
{현재까지 완료된 조치 서술}. {미결 사항 및 다음 단계 서술}.

---

## 보고용 서머리

> **작성 기준: STAR**
> 1. S(상황), T(과제), A(행동), R(결과) 순서. 면접과 평가 보고에 바로 쓸 수 있는 밀도
> 2. 각 항목은 1~3줄. 세부 내용(트랜잭션 ID, 원문, JSON)은 step 파일에
> 3. 진행 중 이슈는 R에 "(진행 중)" 표기, 미결은 STAR 밖 별도 항목
> 4. **내부 이슈 ID(ISS-번호, FT-번호) 금지**. "이전에도 동일 패턴 발생 이력이 있다" 형식으로 서술
> 5. **기술 식별자(payauthz ID 등) 직접 노출 금지**. step 파일에서 관리
> 6. 대상 독자: 사업부와 비기술 담당자도 맥락 파악 가능한 서술 수준 유지

■ S: Situation

{어떤 서비스에서, 어떤 현상이, 왜 문제였는지. 서술형}

■ T: Task

{해결해야 할 과제와 제약 조건. 서술형}

■ A: Action

{구체적으로 수행한 분석, 수정, 테스트. 서술형. 진행 중이면 마지막에 "(진행 중)"}

■ R: Result

{정량 결과와 효과. 서술형. 진행 중이면 "(진행 중)"}

■ 미결

① {구체적인 다음 액션}

## 프레젠테이션 요약

### SS1 개요

개념 정의: {인시던트 유형을 기술 용어로 한 줄 정의}
발생일: {YYYY-MM-DD}
심각도: {상, 중, 하}
영향 범위: {서비스, 가맹점, 결제 수단 등}

### SS2 본론

원인 분석: {근본 원인 1~3줄}
조치 내용: {핵심 대응 행위 요약}

### SS3 결론

재발방지: {구조적 개선사항 한 줄}
시사점: {"~를 통해 ~를 달성한다" 형태}

## 진행 기록

- {today}: 이슈 생성

## 관련 메모

{wbs-link}
- [[10-projects/ISS-{NNN}-{slug}/steps/step-01-{step-slug}|step-01]]
````

### 영향 건수 절 (`{impact-count-section}`)

영향 건수를 적을 때만 허브에 넣습니다. 건수가 없는 이슈에는 제목도 표도 넣지 않아요. 나중에 건수가 생기면 `## 체크리스트` 앞에 이 절을 더합니다.

```markdown
## 영향 건수

| 대상 | 건수 | 세는 단위 | 포함과 제외 | 상태 | 출처와 기간 |
|------|------|-----------|-------------|------|-------------|
| {무엇의 수치인가} | {숫자} | {거래, 주문, 가맹점, 사용자 등} | {부분취소, 재시도, 테스트 거래, 중복 제거 기준} | {확정 / 한 출처 기준 / 추정} | {쿼리나 로그, 조회한 기간, 조회 시각} |

확정에 필요한 자료:

- {대상}: {필요한 자료}, {요청한 곳}
```

- 모르는 칸은 지어내지 않고 `확인 필요`로 적습니다
- `확정`은 서로 다른 출처 2개 이상이 일치할 때만 씁니다. 일치한 출처를 `출처와 기간`에 모두 적어요
- 자료를 받지 못한 기간은 0건이 아니라 `미수신`으로 적습니다. 받은 기간의 수치가 있으면 `건수`에 그 수치를 쓰고, `출처와 기간`에 `미수신: {기간}`을 덧붙입니다
- 같은 대상을 다른 기준으로 센 숫자는 줄을 나눕니다. 한쪽에 임의로 맞추지 않아요
- `확정`이 아닌 줄마다 `확정에 필요한 자료`에 한 줄을 씁니다. 모든 줄이 `확정`이면 이 목록을 지웁니다
- outbound 문안의 건수는 이 표의 값을 씁니다 ([comm-review.md](comm-review.md) F-5)

> **허브 status (#8607 D1)**: 유효값은 `ready | in-progress | done | cancelled`이고 `open`, `closed`는 쓰지 않습니다. 종료 전 값은 step에서 계산해요. step 중 하나라도 `start-date`가 있거나 step이 없으면 `in-progress`, 전부 착수 전이면 `ready`입니다. 새 ISS는 발생 시점에 step-01이 이미 착수된 것으로 보고 step-01 `start-date`에 생성일을 채우므로, 생성 시 허브는 항상 `in-progress`입니다. `ready` 허브(예: #8610에서 `open`을 치환한 허브)는 step에 `start-date`를 처음 채울 때 허브도 `in-progress`로 같이 올려요. `done`, `cancelled`는 사람이 종료를 선언할 때만 씁니다(SKILL.md "종료 절차").

> **내부 공유, 보고용 서머리 작성 시 주의**
> - 내부 공유: 실시간 현황 공유용. 날짜 갱신하며 업데이트. 내부 ID, 기술 식별자 미포함.
> - 보고용 서머리: 이슈 종료 후 회고와 면접용. STAR 구조, 서술형, 내부 ID 없이 작성.

## WBS: `ISS-{NNN} WBS.md`

````markdown
---
type: wbs
created: {today}
start-date: {today}
tags: [timeline, dataviewjs, incident]
status: in-progress
related-iss: [ISS-{NNN}]
---

# ISS-{NNN} WBS

← [[ISS-{NNN} {title}]]

> **동적 렌더링**: `steps/` 폴더의 `incident-step` 파일 frontmatter 기반으로 자동 생성.

---

```dataviewjs
await dv.view("_scripts/gantt/gantt-b");
```

---

## 관련 메모

- [[ISS-{NNN} {title}]]
````

> **WBS frontmatter (#8609 결정)**
> - `type: wbs`: ISS WBS도 서비스 WBS와 같은 `wbs` type을 씁니다(vault `_templates/CLAUDE.md` type 레지스트리). 예전 ISS WBS는 `type: literature`로 남아 있고 #8610에서 치환해요. 서비스 WBS와 섞이지 않도록 데일리 "진행 중 WBS" 쿼리는 `20-areas/` 아래로 범위를 좁혔습니다.
> - `related-iss`: gantt-b(`_scripts/gantt/gantt-b/view.js`)는 `related-iss`를 먼저 읽고, 없을 때만 예전 키 `related-issue`로 되짚습니다. 새 WBS에는 `related-iss`만 적어요. 값은 이 WBS가 속한 ISS 하나지만 허브와 같은 리스트 모양(`[ISS-NNN]`)으로 씁니다. Obsidian은 속성 type을 키 이름마다 vault 전체에서 하나로 두기 때문에, 같은 키를 노트마다 단일 값과 리스트로 섞으면 type 불일치로 표시돼요.
> - 허브 스캔(archive, daily)은 허브를 `type: issue`로 식별하므로 같은 폴더의 WBS `status`를 허브 값으로 읽지 않습니다.

## summary: `ISS-{NNN} summary.md`

인시던트의 **히스토리(맥락과 흐름)를 서사로 파악**하기 위한 노트. hub의 `보고용 서머리`(STAR, 종료 후 보고용 압축)와 목적이 다르다. 이건 **진행 중** 흐름 파악용이다. 생성 시엔 배경 seed만 채우고, steps/comms가 쌓이면 아래 **요약 노트 갱신** 절차로 이어 붙인다.

```markdown
---
type: summary
incident: ISS-{NNN}
created: {today}
updated: {today}
tags: [summary, incident, history]
---

# ISS-{NNN} 요약 (히스토리)

← [[ISS-{NNN} {title}]]

> **목적**: 이 인시던트가 어떤 배경에서 시작돼 어떻게 흘러왔고 지금 어디까지 왔는지 **서사로 파악**한다.
> steps/, comms/, 진행 기록이 쌓일 때마다 갱신한다. **완료/미완 체크가 아니라 맥락과 흐름을 서술**한다.

## 배경

{왜 이 이슈가 시작됐는지: 발생/발견 국면의 맥락. 생성 시 step-01 기준 seed 작성}

## 경과 (시간순 서사)

{steps, comms를 시간순으로 엮은 내러티브. 각 국면을 "무엇이 있었고 → 무엇을 확인했고 → 어디로 갔는지" 로 잇는다. 생성 시엔 placeholder}

- {today}: 이슈 생성, 대응 착수 전

## 현재 상태

{지금 어디까지 왔고 다음은 무엇인지. 진행 중이면 열린 스레드와 다음 방향 명시. 생성 시엔 "이슈 생성 단계"}

## 관련 메모

- [[ISS-{NNN} {title}]]
{wbs-link}
```

> **생성 시엔 `## 배경`만 step-01 기준으로 seed**하고, `## 경과`, `## 현재 상태`는 placeholder로 둔다. 히스토리 축적은 아래 절차가 담당한다.
> summary의 부모 ISS는 `incident`로만 적고 `related-iss`는 쓰지 않습니다. `related-iss`는 후속 ISS와 원본처럼 다른 ISS와의 관계를 나타내는 키라서, 자기 ISS를 넣으면 관계 조회에 잡음이 생겨요 (#8607 D2, D5).

## steps: `steps/step-{NN}-{slug}.md`

각 step마다 생성:

```markdown
---
type: incident-step
incident: ISS-{NNN}
step: {N}
section: {section}     # 발생|발견|조사|원인 분석|조치|후속
star-target: {S|T|A|R} # 이 step이 뒷받침하는 STAR 항목 (S=발생/발견, T=조사/원인분석, A=조치, R=후속)
title: {step 제목}
start-date: {today}    # 미래 step은 비워둠
end-date:
status: {done|in-progress|ready}
---

# {step 제목}

> [!summary] 한눈에
> - {결론, 핵심 수치, 남은 일을 3~5줄로. 본문이 한 화면 안에 끝나면 이 콜아웃을 지운다}

## 상황

{이 단계에서 일어난 일}

## 확인 내용

## 대응

## 완료 조건

- [ ] {완료 기준}

## 참고

> [!info]- 대상과 도구
> {다시 볼 일이 적은 배경, 대상, 실행 절차. 필요 없으면 이 절을 지운다}

---

{back-link}
```

> **가독성 구조**: step이 한 화면(본문 약 40줄)을 넘으면 vault `_templates/CLAUDE.md`의 노트 가독성 구조를 따른다. 맨 위 요약 콜아웃, 결과는 표, 비교할 항목은 요약 표 다음에 접는 콜아웃(`> [!note]- 제목 (핵심 수치)`), 다시 볼 일이 적은 내용은 `## 참고` 아래 접는 콜아웃이다. `## 완료 조건`, `## 관련 메모`처럼 다른 스킬이 찾는 절 제목은 콜아웃 안에 넣지 않는다. 생성 직후처럼 내용이 짧으면 요약 콜아웃과 참고 절을 지운다 (knowledge-labs #9118).

## comms: `comms/YYYY-MM-DD-{slug}.md`

외부 질의와 답변이 발생했을 때 생성:

```markdown
---
type: incident-comm
incident: ISS-{NNN}
date: YYYY-MM-DD
direction: inbound | outbound | both | internal
from: {발신자}
to: {수신자}
status: {received | draft | ...}   # comms 상태 머신(vault _templates/CLAUDE.md)
thread_url: {Slack 스레드 URL}      # Slack이면 필수(slack-intake 중복 대조 키), 아니면 줄째 생략
summary: {한 줄 요약}
---

# YYYY-MM-DD {제목}

{back-link}

## 배경

{이 대화가 오간 이유를 한두 줄로. 앞뒤로 이어지는 comm이 있으면 경로형으로 링크}

## 원문

{채널, 발신자 → 수신자, 시각. 받은 글은 고치지 않고 그대로. Slack은 스레드 링크와 메시지별 시각}

## 번역과 요약

{영문이면 번역, 국문이면 요약. 원문에 없는 판단이나 추정은 넣지 않는다}

## 현황

{지금 상태}

## 완료 조건

- [ ] {참여자가 요청한 것과 그 회신 여부 기준}

## 관련 메모
```

> **outbound 메시지 검토 (필수)**
> 아직 보내지 않은 outbound comm의 영문, 국문 메시지는 파일 저장 전 [comm-review.md](comm-review.md)로 검토한다.
> 1. 초안 작성 완료
> 2. comm-review.md 절차로 검토 (사실 점검, 언어별 문체 점검, 슬랙으로 보낼 글이면 슬랙 서식 점검) → 고친 곳과 뺀 문장을 대화에 보고
> 3. 검토한 문안으로 `## 원문`을 쓰고, `## 번역과 요약`은 그 문안 기준으로 쓴다
> inbound 수신 메시지와 이미 발송한 글은 검토하지 않는다 (원문 보존 원칙).
> `internal` comm은 사실 점검과 문체 점검을 하지 않는다. 슬랙으로 보낼 초안이면 슬랙 서식 점검만 한다.

**규칙**:
- 생성 시 step-01은 `start-date: {today}`(생성일), `status: in-progress`로 씁니다. 발생 시점에 첫 step이 이미 착수된 것으로 봐요. 나머지 step은 `start-date`를 비우고 `status: ready`입니다 (#8609)
- `start-date`: 완료된 step은 실제 날짜, 미래 step은 비워둠
- 허브가 `ready`인데 step에 `start-date`를 채우면 허브 `status`도 `in-progress`로 같이 고칩니다. 한쪽만 커밋하면 린터(`lint-frontmatter.py`)가 계산값 불일치로 커밋을 막거나 경고해요 (#8607 D1)
- `end-date`: 체크리스트 전부 `- [x]` 완료 시만 입력
- `status` 유효값: `ready` (착수 전) / `in-progress` / `done`. `pending` 사용 금지 (린터 차단)
- `cancelled`: 생성 시에는 쓰지 않습니다. ISS를 종료할 때 착수했지만 끝나지 않은 step을 닫는 값이며 `cancelled-date`, `cancelled-reason`을 같이 쓰고 `start-date`는 남겨요 (#8607 D1, SKILL.md "종료 절차")
- 끝나지 않은 step을 `done`으로 적지 않습니다. 착수 전 step을 종료 때 닫으려면 `applicable: false` + `na-reason`을 씁니다 (#8607 D1)
- 외부 회신 대기는 `status`를 바꾸지 않고 `waiting-on`(상대), `waiting-since`, `review-by`(YYYY-MM-DD) 필드를 더합니다. `review-by`가 지나면 정체로 봅니다 (#8607 D1)
- comms의 `type`은 `incident-comm`입니다. `incident-step`은 step 파일 전용이에요 (#8607 D5)
- 파일명: `step-{NN}-{kebab-slug}.md` (두 자리 zero-padding, 한글 사용)
- step 번호 = 실제 작업 선후 관계 (파일 생성 순서 아님)

## 이슈 유형별 기본 steps

### 파트너 문의 대응

| step | section | star-target | 제목 |
|------|---------|-------------|------|
| 01 | 발생 | S | 문의 수신 및 내용 분석 |
| 02 | 조치 | A | 내부/외부 확인 사항 처리 |
| 03 | 후속 | R | 파트너 답변 발송 |

### 운영 인시던트

| step | section | star-target | 제목 |
|------|---------|-------------|------|
| 01 | 발생 | S | 장애 발생 인지 |
| 02 | 발견 | S | 원인 탐색 |
| 03 | 원인 분석 | T | 근본 원인 확인 |
| 04 | 조치 | A | 긴급 조치 실행 |
| 05 | 후속 | R | 재발 방지 및 모니터링 |

### 외부 요청 대응 (API 연동 등)

| step | section | star-target | 제목 |
|------|---------|-------------|------|
| 01 | 발생 | S | 요청 수신 및 분석 |
| 02 | 조사 | T | 스펙/환경 확인 |
| 03 | 조치 | A | 구현 또는 가이드 제공 |
| 04 | 후속 | R | 확인 완료 및 종료 |
