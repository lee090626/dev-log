---
project: lee090626/Tenet
source: https://github.com/lee090626/Tenet/pull/245
date: 2026-12-07
pr: 245
author: lee090626
tags: [GitHub Actions]
generated: auto
merged_at: 2026-12-07T01:37:36Z
---

# ci: CI/CD 전체를 5분 안에

## 개요

lee090626/Tenet의 변경입니다. 파일 2개 (+144/-21), 커밋 2개. 아래 '문제'는 PR 본문에서 그대로 발췌했습니다.

## 주요 기능 / 변경 사항

- ci: CI/CD 전체를 5분 안에 끝내도록 병렬화와 캐시 정리
- ci: 필수 체크 이름 유지, 릴리스 doctest 복구, Lean 통과 결과 재사용

## 사용 기술

`GitHub Actions`

## 변경 파일

- `.github/workflows/ci.yml` — 수정 +103 / -10
- `.github/workflows/release.yml` — 수정 +41 / -11

## 트러블슈팅

### 1. 이번 변경에서 해결한 것

**문제**
Make every CI and Release run finish in under 5 minutes.

**원인**
**diff에서 자동으로 판별하지 못했습니다.** (LLM 키가 없어 자동 요약으로 기록됨 — 직접 보완)

**해결**
변경 파일: .github/workflows/ci.yml, .github/workflows/release.yml

## 커밋

- `75c7d66` ci: CI/CD 전체를 5분 안에 끝내도록 병렬화와 캐시 정리
- `6009aa7` ci: 필수 체크 이름 유지, 릴리스 doctest 복구, Lean 통과 결과 재사용

## 성과 및 배운 점

- 변경 파일 2개, +144 / -21
- 커밋 2개

---

> 자동 생성: PR [lee090626/Tenet#245](https://github.com/lee090626/Tenet/pull/245) · `scripts/devlog.py entry`
