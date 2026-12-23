---
project: lee090626/Tenet
source: https://github.com/lee090626/Tenet/pull/297
date: 2026-12-23
pr: 297
author: lee090626
tags: [Rust]
generated: auto
merged_at: 2026-12-23T05:20:15Z
---

# tenet check에서 필요 없는 탐색과 반복 증명을 없앤다

## 개요

lee090626/Tenet의 변경입니다. 파일 5개 (+170/-24), 커밋 2개. 아래 '문제'는 PR 본문에서 그대로 발췌했습니다.

## 주요 기능 / 변경 사항

- perf: tenet check에서 필요 없는 탐색과 반복 증명을 없앤다
- fix: 기억하는 증명 답의 수를 제한한다

## 사용 기술

`Rust`

## 변경 파일

- `crates/axiom-verify/src/lib.rs` — 수정 +134 / -19
- `crates/axiom-synth/src/lib.rs` — 수정 +21 / -0
- `crates/axiom-cli/src/web.rs` — 수정 +7 / -1
- `crates/axiom-cli/src/main.rs` — 수정 +4 / -2
- `crates/axiom-verify/src/int_check.rs` — 수정 +4 / -2

## 트러블슈팅

### 1. 이번 변경에서 해결한 것

**문제**
`tenet check`는 적힌 답을 증명하면 더 싼 코드를 찾지 않는다. 빌드는 전과 같이 찾는다. - 한 번 답한 Z3 질문은 스레드마다 기억해 다시 풀지 않는다. - 정수 증명은 비트 문제로 바꾸지 않고 정수 그대로 푼다. - 답이 있는지는 입력 하나로 먼저 확인하고, 예시가 있는 `->` 줄은 Z3에 다시 묻지 않는다. - 빌드에서 이미 증명된 답은 다른 후보를 판정하지 못했다는 이유로 실패하지 않는다.

**원인**
**diff에서 자동으로 판별하지 못했습니다.** (LLM 키가 없어 자동 요약으로 기록됨 — 직접 보완)

**해결**
변경 파일: crates/axiom-cli/src/main.rs, crates/axiom-cli/src/web.rs, crates/axiom-synth/src/lib.rs, crates/axiom-verify/src/int_check.rs, crates/axiom-verify/src/lib.rs

## 커밋

- `785642c` perf: tenet check에서 필요 없는 탐색과 반복 증명을 없앤다
- `588ab43` fix: 기억하는 증명 답의 수를 제한한다

## 성과 및 배운 점

- 변경 파일 5개, +170 / -24
- 커밋 2개

---

> 자동 생성: PR [lee090626/Tenet#297](https://github.com/lee090626/Tenet/pull/297) · `scripts/devlog.py entry`
