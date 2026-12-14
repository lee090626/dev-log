---
project: lee090626/travel-discovery
source: https://github.com/lee090626/travel-discovery/pull/47
date: 2026-12-14
pr: 47
author: lee090626
tags: [GitHub Actions, npm, Shell]
generated: auto
merged_at: 2026-12-14T00:25:41Z
---

# ci: PR마다 typecheck, lint, test 실행

## 개요

lee090626/travel-discovery의 변경입니다. 파일 8개 (+98/-9), 커밋 8개. 아래 '문제'는 PR 본문에서 그대로 발췌했습니다.

## 주요 기능 / 변경 사항

- ci: PR마다 typecheck, lint, test 실행
- fix: 파일명이 biome 옵션으로 읽히지 않게 -- 추가
- fix: 공백, 한글, 대괄호 파일명도 lint 대상에 정확히 전달
- chore: engines.node를 실제 최소 요구 버전 >=22.12.0으로 올림

## 사용 기술

`GitHub Actions` · `npm` · `Shell`

## 변경 파일

- `AGENTS.md` — 추가 +51 / -0
- `.github/workflows/ci.yml` — 추가 +27 / -0
- `scripts/lint-changed.sh` — 수정 +12 / -4
- `.github/workflows/refresh-travel-data.yml` — 수정 +3 / -3
- `.gitignore` — 수정 +2 / -0
- `package-lock.json` — 수정 +1 / -1
- `package.json` — 수정 +1 / -1
- `CLAUDE.md` — 추가 +1 / -0

## 트러블슈팅

### 1. 이번 변경에서 해결한 것

**문제**
Why AGENTS.md Enforcement 표의 검사(typecheck, lint, test)를 로컬 판단이 아니라 CI로 강제하기 위해서.

**원인**
**diff에서 자동으로 판별하지 못했습니다.** (LLM 키가 없어 자동 요약으로 기록됨 — 직접 보완)

**해결**
변경 파일: .github/workflows/ci.yml, .github/workflows/refresh-travel-data.yml, .gitignore, AGENTS.md, CLAUDE.md, package-lock.json

## 커밋

- `a8bd237` ci: PR마다 typecheck, lint, test 실행
- `e57166c` fix: 파일명이 biome 옵션으로 읽히지 않게 -- 추가
- `cf9c549` fix: 공백, 한글, 대괄호 파일명도 lint 대상에 정확히 전달
- `2b33ac5` chore: engines.node를 실제 최소 요구 버전 >=22.12.0으로 올림
- `b3dde4e` ci: 데이터 갱신 워크플로도 Node 22로 올림
- `eac675d` ci: checkout, setup-node 액션을 Node 24 기반 v7로 올림
- `c95257d` chore: AGENTS.md와 CLAUDE.md를 git으로 추적
- `cdbb851` Merge remote-tracking branch 'origin/main' into feature/pr-ci

## 성과 및 배운 점

- 변경 파일 8개, +98 / -9
- 커밋 8개

---

> 자동 생성: PR [lee090626/travel-discovery#47](https://github.com/lee090626/travel-discovery/pull/47) · `scripts/devlog.py entry`
