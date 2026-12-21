---
project: lee090626/Tenet
source: https://github.com/lee090626/Tenet/pull/250
date: 2026-12-07
pr: 250
author: lee090626
tags: [Rust]
generated: auto
merged_at: 2026-12-07T05:34:19Z
---

# SpecExpr 자식 순회를 한 곳으로 모음

## 개요

lee090626/Tenet의 변경입니다. 파일 5개 (+272/-625), 커밋 1개. 아래 '문제'는 PR 본문에서 그대로 발췌했습니다.

## 주요 기능 / 변경 사항

- refactor: SpecExpr 자식 순회를 한 곳으로 모은다

## 사용 기술

`Rust`

## 변경 파일

- `crates/axiom-project/src/lib.rs` — 수정 +12 / -244
- `crates/axiom-parser/src/ast.rs` — 수정 +231 / -0
- `crates/axiom-parser/src/lib.rs` — 수정 +21 / -195
- `crates/axiom-verify/src/lib.rs` — 수정 +7 / -149
- `crates/axiom-synth/src/lib.rs` — 수정 +1 / -37

## 트러블슈팅

### 1. 이번 변경에서 해결한 것

**문제**
변경 `SpecExpr`의 모든 변형을 손으로 나열하며 재귀하던 함수 10개를 공통 helper로 바꿨습니다. 각 함수에는 특별히 처리하는 경우만 남겼습니다.

**원인**
**diff에서 자동으로 판별하지 못했습니다.** (LLM 키가 없어 자동 요약으로 기록됨 — 직접 보완)

**해결**
변경 파일: crates/axiom-parser/src/ast.rs, crates/axiom-parser/src/lib.rs, crates/axiom-project/src/lib.rs, crates/axiom-synth/src/lib.rs, crates/axiom-verify/src/lib.rs

## 커밋

- `ad21ece` refactor: SpecExpr 자식 순회를 한 곳으로 모은다

## 성과 및 배운 점

- 변경 파일 5개, +272 / -625
- 커밋 1개

---

> 자동 생성: PR [lee090626/Tenet#250](https://github.com/lee090626/Tenet/pull/250) · `scripts/devlog.py entry`
