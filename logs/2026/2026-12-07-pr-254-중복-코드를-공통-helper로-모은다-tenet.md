---
project: lee090626/Tenet
source: https://github.com/lee090626/Tenet/pull/254
date: 2026-12-07
pr: 254
author: lee090626
tags: [Rust]
generated: auto
merged_at: 2026-12-07T08:04:04Z
---

# 중복 코드를 공통 helper로 모은다

## 개요

lee090626/Tenet의 변경입니다. 파일 10개 (+390/-643), 커밋 2개. 아래 '문제'는 PR 본문에서 그대로 발췌했습니다.

## 주요 기능 / 변경 사항

- refactor: 중복 코드를 공통 helper로 모은다 (Expr::children, SynthArgs, any_length_args)
- test(cli): web 페이지 테스트의 Node 준비 코드를 macro로 모은다

## 사용 기술

`Rust`

## 변경 파일

- `crates/axiom-cli/src/main.rs` — 수정 +137 / -205
- `crates/axiom-cli/src/web.rs` — 수정 +79 / -95
- `crates/axiom-synth/src/lib.rs` — 수정 +34 / -78
- `crates/axiom-verify/src/lean.rs` — 수정 +8 / -82
- `crates/axiom-ami/src/lib.rs` — 수정 +61 / -26
- `crates/axiom-cli/src/js.rs` — 수정 +57 / -29
- `crates/axiom-wasm/src/lib.rs` — 수정 +4 / -41
- `crates/axiom-cli/src/rs.rs` — 수정 +4 / -29
- `crates/axiom-cli/src/go.rs` — 수정 +3 / -29
- `crates/axiom-cli/src/py.rs` — 수정 +3 / -29

## 트러블슈팅

### 1. 이번 변경에서 해결한 것

**문제**
요약 동작은 바꾸지 않고 중복 코드를 공통 helper로 모은다. 10개 파일, 643줄 삭제, 390줄 추가로 순감소는 253줄이다.

**원인**
**diff에서 자동으로 판별하지 못했습니다.** (LLM 키가 없어 자동 요약으로 기록됨 — 직접 보완)

**해결**
변경 파일: crates/axiom-ami/src/lib.rs, crates/axiom-cli/src/go.rs, crates/axiom-cli/src/js.rs, crates/axiom-cli/src/main.rs, crates/axiom-cli/src/py.rs, crates/axiom-cli/src/rs.rs

## 커밋

- `f5ae6d4` refactor: 중복 코드를 공통 helper로 모은다 (Expr::children, SynthArgs, any_length_args)
- `43e6e92` test(cli): web 페이지 테스트의 Node 준비 코드를 macro로 모은다

## 성과 및 배운 점

- 변경 파일 10개, +390 / -643
- 커밋 2개

---

> 자동 생성: PR [lee090626/Tenet#254](https://github.com/lee090626/Tenet/pull/254) · `scripts/devlog.py entry`
