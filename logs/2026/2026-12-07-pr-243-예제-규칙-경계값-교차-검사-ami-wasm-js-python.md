---
project: lee090626/synthetix
source: https://github.com/lee090626/synthetix/pull/243
date: 2026-12-07
pr: 243
author: lee090626
tags: [Rust]
generated: auto
merged_at: 2026-12-07T00:47:13Z
---

# 예제 규칙 경계값 교차 검사 (AMI·WASM·JS·Python)

## 개요

lee090626/synthetix의 변경입니다. 파일 4개 (+840/-89), 커밋 1개. 아래 '문제'는 PR 본문에서 그대로 발췌했습니다.

## 주요 기능 / 변경 사항

- test: 예제 규칙 경계값을 AMI·WASM·JS·Python에서 교차 검사

## 사용 기술

`Rust`

## 변경 파일

- `crates/axiom-cli/tests/example_boundaries.rs` — 추가 +493 / -0
- `crates/axiom-parser/src/simple.rs` — 수정 +260 / -82
- `crates/axiom-synth/src/lib.rs` — 수정 +60 / -3
- `crates/axiom-wasm/src/lib.rs` — 수정 +27 / -4

## 트러블슈팅

### 1. 이번 변경에서 해결한 것

**문제**
변경 - `crates/axiom-cli/tests/example_boundaries.rs`: 모든 예제 규칙을 `need` 상수 경계(c−1, c, c+1)와 32비트 고정 경계에서 AMI 평가기, WASM, 생성된 JS·Python에 넣어 비교한다. 허용된 입력은 모든 대상이 같은 답을 내고 `ensures`를 만족해야 하고, 거부된 입력은 모두 거부해야 한다. Go·Rust는 컴파일 비용 때문에 제외. - CI(`CI` 설정)에서는 node·python3가 없으면 실패한다 (조용히 건너뛰지 않음). - 자식 프로세스 stdin은 별도 스레드에서 써서 파이프 교착을 막는다. - `check_requires`: 마지막 계약의 ABI 입력 수와 `Clauses::new` 결과를 스레드별로 재사용. 키는 `Clauses::new`가 읽는 필드 전부(params, return_type, requires, ensures). - `axiom-wasm`: 같은 바이트의 모듈은 Engine·Module을 재사용. Store·instance는 호출마다 새로 만든다. - `simple.rs`: 번역 루프 분기를 `route()`로 모은 리팩터링. 동작 변경 없음, 분기 테

**원인**
**diff에서 자동으로 판별하지 못했습니다.** (LLM 키가 없어 자동 요약으로 기록됨 — 직접 보완)

**해결**
변경 파일: crates/axiom-cli/tests/example_boundaries.rs, crates/axiom-parser/src/simple.rs, crates/axiom-synth/src/lib.rs, crates/axiom-wasm/src/lib.rs

## 커밋

- `ed0057e` test: 예제 규칙 경계값을 AMI·WASM·JS·Python에서 교차 검사

## 성과 및 배운 점

- 변경 파일 4개, +840 / -89
- 커밋 1개

---

> 자동 생성: PR [lee090626/synthetix#243](https://github.com/lee090626/synthetix/pull/243) · `scripts/devlog.py entry`
