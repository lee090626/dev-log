---
project: lee090626/Figma-Token-Exporter
source: https://github.com/lee090626/Figma-Token-Exporter/pull/34
date: 2026-12-29
pr: 34
author: lee090626
tags: [npm, TypeScript, HTML]
generated: auto
merged_at: 2026-12-29T07:57:09Z
---

# 글자 토큰 내보내기, opacity 단위 변환, --only 옵션 추가

## 개요

lee090626/Figma-Token-Exporter의 변경입니다. 파일 15개 (+434/-87), 커밋 1개. 아래 '문제'는 PR 본문에서 그대로 발췌했습니다.

## 주요 기능 / 변경 사항

- feat: 글자 토큰 내보내기, opacity 단위 변환, --only 옵션 추가

## 사용 기술

`npm` · `TypeScript` · `HTML`

## 변경 파일

- `packages/core/src/index.ts` — 수정 +197 / -49
- `packages/core/src/index.test.ts` — 수정 +100 / -0
- `packages/cli/src/exportTokens.ts` — 수정 +32 / -16
- `docs/roadmap.md` — 수정 +24 / -3
- `README.md` — 수정 +19 / -3
- `packages/cli/src/exportTokens.test.ts` — 수정 +19 / -1
- `packages/plugin/src/ui.html` — 수정 +15 / -5
- `packages/cli/README.md` — 수정 +15 / -0
- `packages/cli/src/runDefaultWorkflow.ts` — 수정 +6 / -3
- `packages/plugin/src/exportVariables.test.ts` — 수정 +2 / -2

## 트러블슈팅

### 1. 이번 변경에서 해결한 것

**문제**
글꼴, 글자 굵기, 줄 높이, 자간을 6가지 파일에 내보내고, Figma의 opacity 50을 0.5로 바꿔 내보내도록 하였습니다. CLI에는 필요한 파일만 만드는 `--only`를 추가하고, 0.4까지의 순서를 `docs/roadmap.md`에 정리하였습니다.

**원인**
**diff에서 자동으로 판별하지 못했습니다.** (LLM 키가 없어 자동 요약으로 기록됨 — 직접 보완)

**해결**
변경 파일: README.md, docs/roadmap.md, packages/cli/README.md, packages/cli/package.json, packages/cli/src/exportTokens.test.ts, packages/cli/src/exportTokens.ts

## 커밋

- `808eaf5` feat: 글자 토큰 내보내기, opacity 단위 변환, --only 옵션 추가

## 성과 및 배운 점

- 변경 파일 15개, +434 / -87
- 커밋 1개

---

> 자동 생성: PR [lee090626/Figma-Token-Exporter#34](https://github.com/lee090626/Figma-Token-Exporter/pull/34) · `scripts/devlog.py entry`
