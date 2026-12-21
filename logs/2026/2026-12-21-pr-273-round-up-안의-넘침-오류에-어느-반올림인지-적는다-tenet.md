---
project: lee090626/Tenet
source: https://github.com/lee090626/Tenet/pull/273
date: 2026-12-21
pr: 273
author: lee090626
tags: [Rust]
generated: auto
merged_at: 2026-12-21T08:04:08Z
---

# round/up 안의 넘침 오류에 어느 반올림인지 적는다

## 개요

lee090626/Tenet의 변경입니다. 파일 1개 (+54/-1), 커밋 1개. 아래 '문제'는 PR 본문에서 그대로 발췌했습니다.

## 주요 기능 / 변경 사항

- fix(parser): round/up 안의 넘침 오류에 어느 반올림인지 적는다

## 사용 기술

`Rust`

## 변경 파일

- `crates/axiom-parser/src/simple.rs` — 수정 +54 / -1

## 트러블슈팅

### 1. 이번 변경에서 해결한 것

**문제**
`round(a / b)`와 `up(a / b)`는 내부에서 덧셈을 먼저 한 뒤 나눕니다. 그 덧셈이 넘칠 때 나오는 오류에, 그 덧셈이 어느 반올림에서 왔는지 덧붙입니다.

**원인**
**diff에서 자동으로 판별하지 못했습니다.** (LLM 키가 없어 자동 요약으로 기록됨 — 직접 보완)

**해결**
변경 파일: crates/axiom-parser/src/simple.rs

## 커밋

- `e740800` fix(parser): round/up 안의 넘침 오류에 어느 반올림인지 적는다

## 성과 및 배운 점

- 변경 파일 1개, +54 / -1
- 커밋 1개

---

> 자동 생성: PR [lee090626/Tenet#273](https://github.com/lee090626/Tenet/pull/273) · `scripts/devlog.py entry`
