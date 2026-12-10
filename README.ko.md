# sr-obsidian

> Obsidian 제텔카스텐 + 프로젝트 문서 관리를 위한 Claude Code 플러그인 — 제텔카스텐 지식 관리와 프로젝트 문서화를 일관된 패턴으로 자동화합니다.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Plugin-blueviolet)](https://claude.ai/code)
[![Status](https://img.shields.io/badge/Status-Early%20Stage-orange)](.)

> [English](./README.md) | 한국어

---

## 배경

Obsidian에서 프로젝트 문서를 관리할 때 항상 같은 패턴이 반복됩니다:

- 새 프로젝트마다 동일한 폴더 구조(허브, WBS, docs/, diagrams/)를 수동으로 생성
- 파일이 추가될수록 허브 노트 링크가 깨지고 방치됨
- 아키텍처 결정이 여러 노트에 흩어져 ADR 추적 불가
- HTML 시각화 파일이 잘못된 위치에 저장되어 Obsidian iframe이 깨짐

sr-obsidian은 실전 검증된 문서 관리 패턴을 스킬로 추상화하여 vault 내 모든 프로젝트에 일관되게 적용합니다.

---

## 문서 계층 원칙

```
docs/reports/{보고서}.md      ← 소스 오브 트루스 (전체 내용·분석·미결 포함)
        ↓ 내용 선별
diagrams/{보고서}.html         ← 전체 시각화 (sr-obsidian:visualize)
        ↓ 보고용 선별
diagrams/{보고서}-delivery.html ← 전달본 (보고·킥오프 등)
```

---

## 스킬 목록

| 스킬 | 호출 | 용도 |
|------|------|------|
| **sr-obsidian** | `/sr-obsidian` | **워크플로우 진입점** — 상황 파악 후 첫 번째 스킬 즉시 호출 |
| capture | `sr-obsidian:capture` | Fleeting 노트 포착 — 키워드만 기록, 00-inbox/ 저장 |
| study | `sr-obsidian:study` | 챕터 literature 노트 → permanent 노트 추출 (2-phase: 분석 → 생성) |
| learn | `sr-obsidian:learn` | 개념, 코드 → 내부 동작을 1차 출처(명세, 고정 태그 소스의 파일:줄, 실행 관측)로 스텝마다 대조한 뒤 흐름 문서 + 시나리오 + flowcast 그림 + 읽는 순서. 조사, 작성, 출처 대조는 각각 다른 에이전트(`learn-researcher`, `learn-writer`, `learn-verifier`)가 맡음. 못 그린 형태는 갭 기록 후 flowcast 승격 제안 |
| wireframe | `sr-obsidian:wireframe` | React SPA 코드 → 화면 사이트맵 + 라우트를 레이아웃 유형으로 묶은 유형별 대표 페이지 와이어프레임(Excalidraw). 명세 작성과 배포 화면 대조는 각각 다른 에이전트(`wireframe-spec-writer`, `wireframe-verifier`)가 맡음. 앱별 설정과 명세는 vault `_scripts/wireframe/{app}/` |
| wiki | `sr-obsidian:wiki` | LLM Wiki 용어 페이지 생성 — scan / create / query / index 모드 |
| radar | `sr-obsidian:radar` | 외부 웹 동향 수집 → 위키 누적 (날짜 로그 + wiki-term 노트) — 스케줄러 자동 실행 |
| scaffold | `sr-obsidian:scaffold` | 제텔카스텐 프로젝트 뼈대 생성 — book / area / vault 모드 |
| iss | `sr-obsidian:iss` | ISS 인시던트/이슈 전체 구조 생성 (hub + WBS + steps/ + comms/). 보내기 전 outbound comm은 외부 플러그인 없이 영문, 국문 문안 검토를 거친다. 슬랙으로 보낼 초안은 글머리표 줄 뒤 빈 줄도 점검한다 |
| hub | `sr-obsidian:hub` | 허브 노트 링크·KPI·ISS 참조 관리 |
| wbs | `sr-obsidian:wbs` | WBS Phase 구성·진행 현황 관리 |
| history | `sr-obsidian:history` | ADR 생성·의사결정 로그·회의록 기록 |
| transcript | `sr-obsidian:transcript` | 영문 AI 회의 전사(Clova/Caret) 번역+STT 보정 → 구조화 회의록 3단 파이프라인 |
| handover | `sr-obsidian:handover` | 누적 기록 종합 인수인계 문서 — 요건 확정 경위·작업 이력·검토한 선택지·미결 항목 |
| visualize | `sr-obsidian:visualize` | MD → HTML 시각화 (claude-visualize 래핑) + diagrams/ 저장·페어드 MD·허브 링크 |
| audit | `sr-obsidian:audit` | 표준 구조 대비 검증 |
| migrate | `sr-obsidian:migrate` | 비표준 파일을 표준 위치로 이관 |
| daily | `sr-obsidian:daily` | 오늘 데일리 노트 생성·갱신 — Issue → 브랜치 → 작성 → 커밋 → PR 자동화 |
| weekly | `sr-obsidian:weekly` | 주간보고 자동화 (목~수 사이클) — 데일리 노트 수집·초안·PR 전 과정 자동화 |
| retro | `sr-obsidian:retro` | 주간 회고 자동화 (월~금 사이클, 주말) — KPI·오픈 이슈 검토·PR 자동화 |
| archive | `sr-obsidian:archive` | 종료된 ISS 일괄 40-archives/ 이동. hub `done` 또는 `cancelled`(레거시 `closed` 인정) + 모든 step 닫힘(완료, 중단, 미적용) + 이동 후 옛 경로 링크 치환 |
| search | `sr-obsidian:search` | vault 자연어 검색 — 어떤 쿼리든 관련 노트 목록 반환 |
| defuddle | `sr-obsidian:defuddle` | URL을 깔끔한 마크다운으로 추출해 00-inbox/ fleeting 노트로 저장 |
| lint-wiki | `sr-obsidian:lint-wiki` | LLM Wiki 품질 검사 — 구조(orphan·dangling link) + 의미론 2단계 |
| canvas | `sr-obsidian:canvas` | Obsidian .canvas 생성·편집 (JSON Canvas) — 타임라인·의존관계 맵·마인드맵 |
| obsidian-bases | `sr-obsidian:obsidian-bases` | Obsidian .base 데이터베이스 뷰 생성·편집 — vault 노트 필터·정렬·집계 |

---

## 표준 폴더 구조

표준은 vault `CLAUDE.md`가 선언하고, `sr-obsidian:audit`가 이 기준으로 검사합니다.

```
{project}/
├── {project-id} 프로젝트 현황.md   ← 허브 (sr-obsidian:hub)
├── {project-id} WBS.md             ← WBS (sr-obsidian:wbs), 소문자 wbs.md도 허용
│
├── docs/                ← 표준 12개 폴더 세트
│   ├── overview/        ← 개요, API 가이드, 온보딩 (단일 진실 흐름 문서)
│   ├── kickoff/         ← 착수 보고, 회의록, HTML 슬라이드 (HTML 허용)
│   ├── constraints/     ← 제약 분석
│   ├── session-design/  ← 세션 설계, 시나리오
│   ├── architecture/    ← 컴포넌트별 아키텍처
│   ├── operations/      ← 정산, 이슈, 테스트 전략, 운영 절차
│   ├── specs/           ← 인터페이스 명세, API 리스트
│   ├── config/          ← 실제 설정값 기록
│   ├── reports/         ← 구축 보고서 (보고서 소스 MD)
│   ├── adr/             ← Architecture Decision Records (sr-obsidian:history)
│   ├── components/      ← 멀티모듈 서비스 한정, 모듈별 PRD, Spec, legacy 번들
│   └── _archive/        ← 구버전 문서 보관
│
├── diagrams/         ← HTML 다이어그램 + 페어드 MD (sr-obsidian:visualize 출력)
├── features/         ← FT-xxx 기능 개발 폴더
├── phases/           ← Phase step 파일
└── meetings/         ← 회의록 (sr-obsidian:history)
```

운영 절차는 `operations/`에 둡니다. 예전 `runbook/` 폴더는 표준 세트에 없어요.

---

## 설치

```bash
# 마켓플레이스 등록
claude plugins marketplace add SeokRae/sr-obsidian

# 설치
claude plugins install sr-obsidian
```

Claude Code 재시작 후 확인:

```bash
claude plugins list
#   ❯ sr-obsidian@sr-obsidian
#     Version: 0.25.0
#     Scope: user
#     Status: ✔ enabled
```

---

## 기여

[CONTRIBUTING.md](./CONTRIBUTING.md) 참고.

## 라이선스

MIT © SeokRae
