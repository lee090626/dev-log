---
project: lee090626/synthetix
source: https://github.com/lee090626/synthetix/pull/255
date: 2026-12-10
pr: 255
author: lee090626
tags: [Rust]
generated: auto
merged_at: 2026-12-10T07:57:49Z
---

# input-limits: 아주 큰 입력이 axiom을 죽이지 않고 바로 실패하게 한다

## 개요

lee090626/synthetix의 변경입니다. 파일 9개 (+1357/-126), 커밋 1개. 아래 '문제'는 PR 본문에서 그대로 발췌했습니다.

## 주요 기능 / 변경 사항

- fix: 아주 큰 입력이 axiom을 죽이지 않고 바로 실패하게 한다

## 사용 기술

`Rust`

## 변경 파일

- `crates/axiom-cli/tests/input_limits.rs` — 추가 +542 / -0
- `crates/axiom-parser/src/types.rs` — 수정 +216 / -60
- `crates/axiom-project/src/lib.rs` — 수정 +249 / -25
- `crates/axiom-parser/src/simple.rs` — 수정 +203 / -39
- `crates/axiom-parser/src/parser.rs` — 수정 +97 / -2
- `docs/writing-specs.md` — 수정 +28 / -0
- `CHANGELOG.md` — 수정 +9 / -0
- `crates/axiom-parser/src/ast.rs` — 수정 +9 / -0
- `editors/vscode/CHANGELOG.md` — 수정 +4 / -0

## 트러블슈팅

### 1. 이번 변경에서 해결한 것

**문제**
`axiom`(`axiom dev` 포함)을 죽이거나 몇 분씩 멈추게 하던 입력을 찾아, 모두 밀리초 안에 줄·규칙을 짚는 오류로 끝나게 했습니다.

**원인**
**diff에서 자동으로 판별하지 못했습니다.** (LLM 키가 없어 자동 요약으로 기록됨 — 직접 보완)

**해결**
변경 파일: CHANGELOG.md, crates/axiom-cli/tests/input_limits.rs, crates/axiom-parser/src/ast.rs, crates/axiom-parser/src/parser.rs, crates/axiom-parser/src/simple.rs, crates/axiom-parser/src/types.rs

## 커밋

- `2f4f9e0` fix: 아주 큰 입력이 axiom을 죽이지 않고 바로 실패하게 한다

## 성과 및 배운 점

- 변경 파일 9개, +1357 / -126
- 커밋 1개

---

> 자동 생성: PR [lee090626/synthetix#255](https://github.com/lee090626/synthetix/pull/255) · `scripts/devlog.py entry`
