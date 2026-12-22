---
project: lee090626/Tenet
source: https://github.com/lee090626/Tenet/pull/281
date: 2026-12-21
pr: 281
author: lee090626
tags: [GitHub Actions]
generated: auto
merged_at: 2026-12-21T11:09:41Z
---

# CI의 develop 트리거와 중복 .gitignore 정리

## 개요

lee090626/Tenet의 변경입니다. 파일 3개 (+1/-3), 커밋 1개. 아래 '문제'는 PR 본문에서 그대로 발췌했습니다.

## 주요 기능 / 변경 사항

- chore: CI의 develop 트리거와 중복 .gitignore를 정리한다 (#280)

## 사용 기술

`GitHub Actions`

## 변경 파일

- `.github/workflows/ci.yml` — 수정 +1 / -1
- `crates/axiom-ami/.gitignore` — 삭제 +0 / -1
- `crates/axiom-parser/.gitignore` — 삭제 +0 / -1

## 트러블슈팅

### 1. 이번 변경에서 해결한 것

**문제**
변경 내용 - `ci.yml` push 트리거를 `[develop, main]` → `[main]`. `develop`은 11-27 이후 커밋이 없고 내용이 모두 main에 있다. - `crates/axiom-ami/.gitignore`, `crates/axiom-parser/.gitignore` 삭제. 둘 다 `/target` 한 줄이고 루트 `.gitignore`의 `target/`이 이미 덮는다.

**원인**
**diff에서 자동으로 판별하지 못했습니다.** (LLM 키가 없어 자동 요약으로 기록됨 — 직접 보완)

**해결**
변경 파일: .github/workflows/ci.yml, crates/axiom-ami/.gitignore, crates/axiom-parser/.gitignore

## 커밋

- `ac1500a` chore: CI의 develop 트리거와 중복 .gitignore를 정리한다 (#280)

## 성과 및 배운 점

- 변경 파일 3개, +1 / -3
- 커밋 1개

---

> 자동 생성: PR [lee090626/Tenet#281](https://github.com/lee090626/Tenet/pull/281) · `scripts/devlog.py entry`
