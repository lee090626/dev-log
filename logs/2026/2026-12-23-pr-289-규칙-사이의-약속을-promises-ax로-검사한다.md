---
project: lee090626/Tenet
source: https://github.com/lee090626/Tenet/pull/289
date: 2026-12-23
pr: 289
author: lee090626
tags: [Rust]
generated: auto
merged_at: 2026-12-23T02:21:37Z
---

# 규칙 사이의 약속을 promises.ax로 검사한다

## 개요

lee090626/Tenet의 변경입니다. 파일 20개 (+1945/-23), 커밋 2개. 아래 '문제'는 PR 본문에서 그대로 발췌했습니다.

## 주요 기능 / 변경 사항

- feat: 규칙 사이의 약속을 promises.ax로 검사한다
- fix: 약속과 규칙의 음수 설정이 다르거나 입력의 뺄셈이 넘치면 막는다

## 사용 기술

`Rust`

## 변경 파일

- `crates/axiom-verify/src/promise.rs` — 추가 +446 / -0
- `crates/axiom-project/src/promises.rs` — 추가 +378 / -0
- `crates/axiom-cli/tests/promises.rs` — 추가 +373 / -0
- `crates/axiom-parser/src/promises.rs` — 추가 +213 / -0
- `crates/axiom-cli/src/promises.rs` — 추가 +147 / -0
- `crates/axiom-cli/tests/promises/shop.ax` — 추가 +77 / -0
- `docs/writing-specs.md` — 수정 +74 / -1
- `crates/axiom-cli/src/web.rs` — 수정 +67 / -5
- `crates/axiom-cli/tests/promises/fees.ax` — 추가 +61 / -0
- `crates/axiom-cli/src/main.rs` — 수정 +44 / -8

## 트러블슈팅

### 1. 이번 변경에서 해결한 것

**문제**
프로젝트의 `promises.ax`에 "환불은 상품 금액을 넘지 않는다"처럼 여러 규칙 사이의 약속을 적으면 `tenet check`, `build`, `dev`가 증명한다. 약속에 나온 규칙이 받아들이는 입력 전부를 검사하고, 증명된 약속만 통과한다. - `tenet check --promises FILE`은 `main`의 원래 약속으로 규칙을 검사한다. PR에서 약속을 지우거나 고쳐도 원래 약속이 그대로 검사된다.

**원인**
**diff에서 자동으로 판별하지 못했습니다.** (LLM 키가 없어 자동 요약으로 기록됨 — 직접 보완)

**해결**
변경 파일: README.ko.md, README.md, crates/axiom-cli/src/diff.rs, crates/axiom-cli/src/main.rs, crates/axiom-cli/src/promises.rs, crates/axiom-cli/src/web.rs

## 커밋

- `5d92fca` feat: 규칙 사이의 약속을 promises.ax로 검사한다
- `a84789f` fix: 약속과 규칙의 음수 설정이 다르거나 입력의 뺄셈이 넘치면 막는다

## 성과 및 배운 점

- 변경 파일 20개, +1945 / -23
- 커밋 2개

---

> 자동 생성: PR [lee090626/Tenet#289](https://github.com/lee090626/Tenet/pull/289) · `scripts/devlog.py entry`
