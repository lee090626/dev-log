---
project: lee090626/synthetix
source: https://github.com/lee090626/synthetix/pull/239
date: 2026-12-05
pr: 239
author: lee090626
tags: [Rust]
generated: auto
merged_at: 2026-12-05T17:28:47Z
---

# 쓰이지 않는 synthesize_wasm 래퍼 두 개 제거

## 개요

lee090626/synthetix의 변경입니다. 파일 1개 (+2/-18), 커밋 1개. 아래 '문제'는 PR 본문에서 그대로 발췌했습니다.

## 주요 기능 / 변경 사항

- refactor(synth): 쓰이지 않는 synthesize_wasm 래퍼 두 개 제거

## 사용 기술

`Rust`

## 변경 파일

- `crates/axiom-synth/src/lib.rs` — 수정 +2 / -18

## 트러블슈팅

### 1. 이번 변경에서 해결한 것

**문제**
변경 `synthesize_wasm_with_options`, `synthesize_wasm_with_diagnostic`는 `synthesize_wasm` 안에서만 호출되는 중간 래퍼였습니다. `synthesize_wasm`이 `synthesize_wasm_with_metrics`를 직접 호출하도록 바꿨고 동작은 같습니다. (+2 / −18)

**원인**
**diff에서 자동으로 판별하지 못했습니다.** (LLM 키가 없어 자동 요약으로 기록됨 — 직접 보완)

**해결**
변경 파일: crates/axiom-synth/src/lib.rs

## 커밋

- `1ff43d5` refactor(synth): 쓰이지 않는 synthesize_wasm 래퍼 두 개 제거

## 성과 및 배운 점

- 변경 파일 1개, +2 / -18
- 커밋 1개

---

> 자동 생성: PR [lee090626/synthetix#239](https://github.com/lee090626/synthetix/pull/239) · `scripts/devlog.py entry`
