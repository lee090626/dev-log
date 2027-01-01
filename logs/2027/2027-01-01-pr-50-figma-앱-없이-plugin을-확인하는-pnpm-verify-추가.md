---
project: lee090626/Figma-Token-Exporter
source: https://github.com/lee090626/Figma-Token-Exporter/pull/50
date: 2027-01-01
pr: 50
author: lee090626
tags: [GitHub Actions, npm]
generated: auto
merged_at: 2027-01-01T07:04:41Z
---

# Figma 앱 없이 Plugin을 확인하는 pnpm verify 추가

## 개요

lee090626/Figma-Token-Exporter의 변경입니다. 파일 8개 (+582/-1), 커밋 1개. 아래 '문제'는 PR 본문에서 그대로 발췌했습니다.

## 주요 기능 / 변경 사항

- test: Figma 앱 없이 Plugin을 끝까지 확인하는 pnpm verify 추가

## 사용 기술

`GitHub Actions` · `npm`

## 변경 파일

- `packages/plugin/verify/run.mjs` — 추가 +362 / -0
- `packages/plugin/verify/figma.mjs` — 추가 +138 / -0
- `packages/plugin/verify/document.mjs` — 추가 +67 / -0
- `pnpm-lock.yaml` — 수정 +10 / -0
- `CLAUDE.md` — 수정 +2 / -1
- `.github/workflows/ci.yml` — 수정 +1 / -0
- `package.json` — 수정 +1 / -0
- `packages/plugin/package.json` — 수정 +1 / -0

## 트러블슈팅

### 1. 이번 변경에서 해결한 것

**문제**
_Requested by **이형석** · [project thread](https://claude.ai/code/project/chan_0182aWcJwT4WYdUobbQWLxHo?thread=cmsg_0182aWcJwT4WYdUobbQWLxHo6Nn8AsbLXLutxNnVdWsRgz)_

**원인**
**diff에서 자동으로 판별하지 못했습니다.** (LLM 키가 없어 자동 요약으로 기록됨 — 직접 보완)

**해결**
변경 파일: .github/workflows/ci.yml, CLAUDE.md, package.json, packages/plugin/package.json, packages/plugin/verify/document.mjs, packages/plugin/verify/figma.mjs

## 커밋

- `b018ce6` test: Figma 앱 없이 Plugin을 끝까지 확인하는 pnpm verify 추가

## 성과 및 배운 점

- 변경 파일 8개, +582 / -1
- 커밋 1개

---

> 자동 생성: PR [lee090626/Figma-Token-Exporter#50](https://github.com/lee090626/Figma-Token-Exporter/pull/50) · `scripts/devlog.py entry`
