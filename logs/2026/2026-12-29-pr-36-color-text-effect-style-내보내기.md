---
project: lee090626/Figma-Token-Exporter
source: https://github.com/lee090626/Figma-Token-Exporter/pull/36
date: 2026-12-29
pr: 36
author: lee090626
tags: [npm, TypeScript, HTML]
generated: auto
merged_at: 2026-12-29T08:47:54Z
---

# Color, Text, Effect style 내보내기

## 개요

lee090626/Figma-Token-Exporter의 변경입니다. 파일 16개 (+610/-67), 커밋 1개. 아래 '문제'는 PR 본문에서 그대로 발췌했습니다.

## 주요 기능 / 변경 사항

- feat: Color, Text, Effect style 내보내기

## 사용 기술

`npm` · `TypeScript` · `HTML`

## 변경 파일

- `packages/core/src/index.ts` — 수정 +191 / -25
- `packages/core/src/styles.ts` — 추가 +176 / -0
- `packages/core/src/styles.test.ts` — 추가 +120 / -0
- `packages/plugin/src/exportVariables.ts` — 수정 +22 / -14
- `packages/plugin/src/ui.html` — 수정 +21 / -8
- `README.md` — 수정 +24 / -3
- `packages/plugin/src/code.ts` — 수정 +19 / -8
- `packages/plugin/src/exportVariables.test.ts` — 수정 +14 / -2
- `packages/cli/README.md` — 수정 +12 / -0
- `packages/cli/src/sync.ts` — 수정 +3 / -2

## 트러블슈팅

### 1. 이번 변경에서 해결한 것

**문제**
Variables 없이 Style로 만든 색, 글자, 그림자도 6가지 파일에 나가도록 하였습니다. Style에 연결된 변수가 라이트·다크마다 다르면 mode별 값도 함께 나갑니다.

**원인**
**diff에서 자동으로 판별하지 못했습니다.** (LLM 키가 없어 자동 요약으로 기록됨 — 직접 보완)

**해결**
변경 파일: README.md, packages/cli/README.md, packages/cli/package.json, packages/cli/src/exportTokens.test.ts, packages/cli/src/sync.ts, packages/core/README.md

## 커밋

- `db8b65f` feat: Color, Text, Effect style 내보내기

## 성과 및 배운 점

- 변경 파일 16개, +610 / -67
- 커밋 1개

---

> 자동 생성: PR [lee090626/Figma-Token-Exporter#36](https://github.com/lee090626/Figma-Token-Exporter/pull/36) · `scripts/devlog.py entry`
