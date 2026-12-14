---
project: lee090626/travel-discovery
source: https://github.com/lee090626/travel-discovery/pull/49
date: 2026-12-14
pr: 49
author: lee090626
tags: [GitHub Actions]
generated: auto
merged_at: 2026-12-14T00:51:40Z
---

# ci: PR마다 smoke 검증을 별도 job으로 돌린다

## 개요

lee090626/travel-discovery의 변경입니다. 파일 2개 (+26/-0), 커밋 1개. 아래 '문제'는 PR 본문에서 그대로 발췌했습니다.

## 주요 기능 / 변경 사항

- ci: PR마다 smoke 검증을 별도 job으로 돌린다

## 사용 기술

`GitHub Actions`

## 변경 파일

- `.github/workflows/ci.yml` — 수정 +25 / -0
- `AGENTS.md` — 수정 +1 / -0

## 트러블슈팅

### 1. 이번 변경에서 해결한 것

**문제**
Why #48에서 추가한 `npm run test:smoke`가 로컬에서만 돌고 있었다. PR마다 "빌드한 사이트가 실제로 뜨고 핵심 화면이 동작한다"를 CI가 확인하게 한다.

**원인**
**diff에서 자동으로 판별하지 못했습니다.** (LLM 키가 없어 자동 요약으로 기록됨 — 직접 보완)

**해결**
변경 파일: .github/workflows/ci.yml, AGENTS.md

## 커밋

- `4df07b0` ci: PR마다 smoke 검증을 별도 job으로 돌린다

## 성과 및 배운 점

- 변경 파일 2개, +26 / -0
- 커밋 1개

---

> 자동 생성: PR [lee090626/travel-discovery#49](https://github.com/lee090626/travel-discovery/pull/49) · `scripts/devlog.py entry`
