---
project: lee090626/Figma-Token-Exporter
source: https://github.com/lee090626/Figma-Token-Exporter/pull/35
date: 2026-12-29
pr: 35
author: lee090626
tags: [npm, TypeScript, HTML]
generated: auto
merged_at: 2026-12-29T08:40:50Z
---

# 설정 파일, init, paste 명령과 토큰 복사 버튼 추가

## 개요

lee090626/Figma-Token-Exporter의 변경입니다. 파일 16개 (+497/-43), 커밋 1개. 아래 '문제'는 PR 본문에서 그대로 발췌했습니다.

## 주요 기능 / 변경 사항

- feat: 설정 파일, init, paste 명령과 토큰 복사 버튼 추가

## 사용 기술

`npm` · `TypeScript` · `HTML`

## 변경 파일

- `packages/cli/src/project.test.ts` — 추가 +106 / -0
- `packages/cli/src/paste.ts` — 추가 +75 / -0
- `packages/cli/src/init.ts` — 추가 +72 / -0
- `packages/cli/src/config.ts` — 추가 +47 / -0
- `packages/cli/src/runDefaultWorkflow.ts` — 수정 +22 / -17
- `docs/roadmap.md` — 수정 +27 / -4
- `packages/plugin/src/ui.html` — 수정 +23 / -8
- `packages/cli/src/exportTokens.ts` — 수정 +20 / -10
- `packages/cli/src/index.ts` — 수정 +23 / -0
- `packages/cli/README.md` — 수정 +22 / -0

## 트러블슈팅

### 1. 이번 변경에서 해결한 것

**문제**
Plugin에서 토큰을 복사하고 `npx figma-token paste`만 실행하면 되도록 하였습니다. 설정은 `figma-token.config.json`에 한 번만 적고, `init`이 프로젝트에 맞게 만들어 줍니다. v1.0.0까지의 순서를 `docs/roadmap.md`에 정리하였습니다.

**원인**
**diff에서 자동으로 판별하지 못했습니다.** (LLM 키가 없어 자동 요약으로 기록됨 — 직접 보완)

**해결**
변경 파일: README.md, docs/roadmap.md, packages/cli/README.md, packages/cli/package.json, packages/cli/src/config.ts, packages/cli/src/exportTokens.ts

## 커밋

- `62269f7` feat: 설정 파일, init, paste 명령과 토큰 복사 버튼 추가

## 성과 및 배운 점

- 변경 파일 16개, +497 / -43
- 커밋 1개

---

> 자동 생성: PR [lee090626/Figma-Token-Exporter#35](https://github.com/lee090626/Figma-Token-Exporter/pull/35) · `scripts/devlog.py entry`
