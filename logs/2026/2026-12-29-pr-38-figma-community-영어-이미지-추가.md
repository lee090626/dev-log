---
project: lee090626/Figma-Token-Exporter
source: https://github.com/lee090626/Figma-Token-Exporter/pull/38
date: 2026-12-29
pr: 38
author: lee090626
tags: [npm, TypeScript]
generated: auto
merged_at: 2026-12-29T10:48:20Z
---

# Figma Community 영어 이미지 추가

## 개요

lee090626/Figma-Token-Exporter의 변경입니다. 파일 12개 (+145/-11), 커밋 2개. 아래 '문제'는 PR 본문에서 그대로 발췌했습니다.

## 주요 기능 / 변경 사항

- docs: Figma Community 영어 이미지 추가
- fix: paste가 보여주는 변경 목록 수정

## 사용 기술

`npm` · `TypeScript`

## 변경 파일

- `docs/roadmap.md` — 수정 +124 / -3
- `packages/core/src/index.ts` — 수정 +7 / -3
- `packages/core/src/index.test.ts` — 수정 +8 / -0
- `packages/cli/src/project.test.ts` — 수정 +2 / -2
- `packages/cli/src/init.ts` — 수정 +2 / -1
- `packages/cli/package.json` — 수정 +1 / -1
- `packages/cli/src/paste.ts` — 수정 +1 / -1
- `portfolio-captures/community/changes-v1.0.0-en.png` — 추가 +0 / -0
- `portfolio-captures/community/check-v1.0.0-en.png` — 추가 +0 / -0
- `portfolio-captures/community/connect-v1.0.0-en.png` — 추가 +0 / -0

## 트러블슈팅

### 1. 이번 변경에서 해결한 것

**문제**
`paste` 변경 목록에서 이름이 같은 토큰을 종류와 함께 표시 - mode별로 갈리기 시작한 토큰을 삭제와 추가 대신 변경 하나로 표시 - `init --ci`가 만드는 workflow가 `figma-token@1`을 쓰도록 변경 - 2.0.0까지의 로드맵과 영어 Community 이미지 추가

**원인**
**diff에서 자동으로 판별하지 못했습니다.** (LLM 키가 없어 자동 요약으로 기록됨 — 직접 보완)

**해결**
변경 파일: docs/roadmap.md, packages/cli/package.json, packages/cli/src/init.ts, packages/cli/src/paste.ts, packages/cli/src/project.test.ts, packages/core/src/index.test.ts

## 커밋

- `50c3ceb` docs: Figma Community 영어 이미지 추가
- `972a06b` fix: paste가 보여주는 변경 목록 수정

## 성과 및 배운 점

- 변경 파일 12개, +145 / -11
- 커밋 2개

---

> 자동 생성: PR [lee090626/Figma-Token-Exporter#38](https://github.com/lee090626/Figma-Token-Exporter/pull/38) · `scripts/devlog.py entry`
