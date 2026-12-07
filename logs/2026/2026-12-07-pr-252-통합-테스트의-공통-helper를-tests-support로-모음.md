---
project: lee090626/synthetix
source: https://github.com/lee090626/synthetix/pull/252
date: 2026-12-07
pr: 252
author: lee090626
tags: [Rust]
generated: auto
merged_at: 2026-12-07T06:37:54Z
---

# 통합 테스트의 공통 helper를 tests/support로 모음

## 개요

lee090626/synthetix의 변경입니다. 파일 18개 (+343/-675), 커밋 2개. 아래 '문제'는 PR 본문에서 그대로 발췌했습니다.

## 주요 기능 / 변경 사항

- test(cli): 통합 테스트의 공통 helper를 tests/support로 모은다
- test(cli): axiom run 결과 확인은 이전처럼 stdout만 본다

## 사용 기술

`Rust`

## 변경 파일

- `crates/axiom-cli/tests/any_length.rs` — 수정 +37 / -168
- `crates/axiom-cli/tests/support/mod.rs` — 추가 +173 / -0
- `crates/axiom-cli/tests/types.rs` — 수정 +20 / -122
- `crates/axiom-cli/tests/recursion.rs` — 수정 +17 / -115
- `crates/axiom-cli/tests/repeat.rs` — 수정 +17 / -115
- `crates/axiom-cli/tests/big_numbers.rs` — 수정 +10 / -21
- `crates/axiom-cli/tests/list_calls.rs` — 수정 +11 / -18
- `crates/axiom-cli/tests/page_run.rs` — 수정 +12 / -11
- `crates/axiom-cli/tests/text_choice.rs` — 수정 +4 / -18
- `crates/axiom-cli/tests/module_imports.rs` — 수정 +5 / -16

## 트러블슈팅

### 1. 이번 변경에서 해결한 것

**문제**
변경 `crates/axiom-cli/tests/`의 파일마다 따로 들어 있던 helper를 `tests/support/mod.rs` 하나로 모았습니다.

**원인**
**diff에서 자동으로 판별하지 못했습니다.** (LLM 키가 없어 자동 요약으로 기록됨 — 직접 보완)

**해결**
변경 파일: crates/axiom-cli/tests/any_length.rs, crates/axiom-cli/tests/big_numbers.rs, crates/axiom-cli/tests/go_emit.rs, crates/axiom-cli/tests/init_project.rs, crates/axiom-cli/tests/js_emit.rs, crates/axiom-cli/tests/list_calls.rs

## 커밋

- `243c0b2` test(cli): 통합 테스트의 공통 helper를 tests/support로 모은다
- `133cb81` test(cli): axiom run 결과 확인은 이전처럼 stdout만 본다

## 성과 및 배운 점

- 변경 파일 18개, +343 / -675
- 커밋 2개

---

> 자동 생성: PR [lee090626/synthetix#252](https://github.com/lee090626/synthetix/pull/252) · `scripts/devlog.py entry`
