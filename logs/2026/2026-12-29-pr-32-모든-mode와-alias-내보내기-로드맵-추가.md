---
project: lee090626/Figma-Token-Exporter
source: https://github.com/lee090626/Figma-Token-Exporter/pull/32
date: 2026-12-29
pr: 32
author: lee090626
tags: [npm, TypeScript, HTML]
generated: auto
merged_at: 2026-12-29T06:17:45Z
---

# 모든 mode와 alias 내보내기, 로드맵 추가

## 개요

lee090626/Figma-Token-Exporter의 변경입니다. 파일 17개 (+722/-98), 커밋 1개. 아래 '문제'는 PR 본문에서 그대로 발췌했습니다.

## 주요 기능 / 변경 사항

- feat: 모든 mode와 alias 내보내기, 로드맵 추가

## 사용 기술

`npm` · `TypeScript` · `HTML`

## 변경 파일

- `packages/core/src/index.ts` — 수정 +303 / -45
- `packages/core/src/index.test.ts` — 수정 +160 / -1
- `packages/plugin/src/ui.html` — 수정 +39 / -20
- `packages/plugin/src/code.ts` — 수정 +39 / -10
- `README.md` — 수정 +39 / -4
- `docs/roadmap.md` — 추가 +30 / -0
- `packages/plugin/src/code.test.ts` — 수정 +25 / -0
- `packages/cli/src/sync.ts` — 수정 +17 / -6
- `packages/cli/src/sync.test.ts` — 수정 +16 / -2
- `packages/cli/README.md` — 수정 +16 / -1

## 트러블슈팅

### 1. 이번 변경에서 해결한 것

**문제**
모든 mode와 alias 관계를 6가지 파일에 내보내도록 하였습니다. 라이브러리 참조, Figma scope, 한글 이름도 지원하고, 앞으로의 순서를 `docs/roadmap.md`에 정리하였습니다.

**원인**
**diff에서 자동으로 판별하지 못했습니다.** (LLM 키가 없어 자동 요약으로 기록됨 — 직접 보완)

**해결**
변경 파일: README.md, docs/roadmap.md, packages/cli/README.md, packages/cli/package.json, packages/cli/src/exportTokens.ts, packages/cli/src/index.ts

## 커밋

- `996451c` feat: 모든 mode와 alias 내보내기, 로드맵 추가

## 성과 및 배운 점

- 변경 파일 17개, +722 / -98
- 커밋 1개

---

> 자동 생성: PR [lee090626/Figma-Token-Exporter#32](https://github.com/lee090626/Figma-Token-Exporter/pull/32) · `scripts/devlog.py entry`
