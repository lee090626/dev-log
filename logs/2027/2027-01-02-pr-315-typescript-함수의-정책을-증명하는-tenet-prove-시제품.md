---
project: lee090626/Tenet
source: https://github.com/lee090626/Tenet/pull/315
date: 2027-01-02
pr: 315
author: lee090626
tags: [Rust, TypeScript]
generated: auto
merged_at: 2027-01-02T10:04:58Z
---

# TypeScript 함수의 정책을 증명하는 `tenet prove` 시제품

## 개요

lee090626/Tenet의 변경입니다. 파일 32개 (+6181/-31), 커밋 1개. 아래 '문제'는 PR 본문에서 그대로 발췌했습니다.

## 주요 기능 / 변경 사항

- feat: TypeScript 함수가 정책을 지키는지 증명하는 `tenet prove` 시제품

## 사용 기술

`Rust` · `TypeScript`

## 변경 파일

- `crates/axiom-ts/src/translate.rs` — 추가 +1201 / -0
- `crates/axiom-ts/src/read.rs` — 추가 +871 / -0
- `Cargo.lock` — 수정 +704 / -1
- `crates/axiom-cli/tests/prove.rs` — 추가 +600 / -0
- `crates/axiom-prove/src/graph.rs` — 추가 +453 / -0
- `crates/axiom-prove/src/decide.rs` — 추가 +424 / -0
- `crates/axiom-cli/src/prove.rs` — 추가 +381 / -0
- `crates/axiom-prove/src/hunt.rs` — 추가 +287 / -0
- `crates/axiom-ts/src/run.rs` — 추가 +258 / -0
- `crates/axiom-ts/tests/agree.rs` — 추가 +254 / -0

## 트러블슈팅

### 1. 이번 변경에서 해결한 것

**문제**
_Requested by **이형석** · [project thread](https://claude.ai/code/project/chan_0182aWcJwT4WYdUobbQWLxHo?thread=cmsg_0182aWcJwT4WYdUobbQWLxHoSuTksAkrknuV9QZnrQsZYf)_

**원인**
**diff에서 자동으로 판별하지 못했습니다.** (LLM 키가 없어 자동 요약으로 기록됨 — 직접 보완)

**해결**
변경 파일: CLAUDE.md, Cargo.lock, Cargo.toml, README.ko.md, README.md, crates/axiom-cli/Cargo.toml

## 커밋

- `354110c` feat: TypeScript 함수가 정책을 지키는지 증명하는 `tenet prove` 시제품

## 성과 및 배운 점

- 변경 파일 32개, +6181 / -31
- 커밋 1개

---

> 자동 생성: PR [lee090626/Tenet#315](https://github.com/lee090626/Tenet/pull/315) · `scripts/devlog.py entry`
