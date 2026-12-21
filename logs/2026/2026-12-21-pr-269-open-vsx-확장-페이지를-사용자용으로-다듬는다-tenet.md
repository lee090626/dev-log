---
project: lee090626/Tenet
source: https://github.com/lee090626/Tenet/pull/269
date: 2026-12-21
pr: 269
author: lee090626
tags: [npm]
generated: auto
merged_at: 2026-12-21T03:25:11Z
---

# Open VSX 확장 페이지를 사용자용으로 다듬는다

## 개요

lee090626/Tenet의 변경입니다. 파일 2개 (+97/-25), 커밋 1개. 아래 '문제'는 PR 본문에서 그대로 발췌했습니다.

## 주요 기능 / 변경 사항

- docs(vscode): 확장 페이지를 사용자용으로 다시 쓰고 링크·키워드를 더한다

## 사용 기술

`npm`

## 변경 파일

- `editors/vscode/README.md` — 수정 +72 / -23
- `editors/vscode/package.json` — 수정 +25 / -2

## 트러블슈팅

### 1. 이번 변경에서 해결한 것

**문제**
`editors/vscode/README.md`: Open VSX 페이지에 그대로 보이는 README를 사용자용으로 다시 썼다. 규칙 예시 → 기능(저장 시 검사와 Problems 패널, 문법 강조, 자동완성, hover, 포맷, Run/Dev 버튼) → 시작하기(확장에 CLI가 들어 있고, 터미널 빌드는 `npm install -g synthetix-cli`) → 설정 표 → 문서 링크 순이다. 기여자용 메모는 마지막 "Developing this extension" 절로 내렸다. 링크는 모두 절대 주소라 VSIX 안에서도 깨지지 않는다. - `editors/vscode/package.json`: - description을 지금 제품 방향(규칙 → 증명 → 여러 언어 코드)에 맞췄다. - `repository`(directory 포함), `homepage`, `bugs`를 더해 페이지에 링크가 생긴다. - `keywords`(formal verification, smt, z3, webassembly 등)와 분류 `Snippets`, `Formatters`를 더했다. - 표시 이름은 Tenet 그대로다.

**원인**
**diff에서 자동으로 판별하지 못했습니다.** (LLM 키가 없어 자동 요약으로 기록됨 — 직접 보완)

**해결**
변경 파일: editors/vscode/README.md, editors/vscode/package.json

## 커밋

- `a881453` docs(vscode): 확장 페이지를 사용자용으로 다시 쓰고 링크·키워드를 더한다

## 성과 및 배운 점

- 변경 파일 2개, +97 / -25
- 커밋 1개

---

> 자동 생성: PR [lee090626/Tenet#269](https://github.com/lee090626/Tenet/pull/269) · `scripts/devlog.py entry`
