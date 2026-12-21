---
project: lee090626/Tenet
source: https://github.com/lee090626/Tenet/pull/249
date: 2026-12-07
pr: 249
author: lee090626
tags: [Rust]
generated: auto
merged_at: 2026-12-07T04:58:46Z
---

# web.rs 중복 코드를 공통 함수로 합침

## 개요

lee090626/Tenet의 변경입니다. 파일 1개 (+140/-305), 커밋 1개. 아래 '문제'는 PR 본문에서 그대로 발췌했습니다.

## 주요 기능 / 변경 사항

- refactor(cli): web.rs의 중복 코드를 공통 함수로 합친다

## 사용 기술

`Rust`

## 변경 파일

- `crates/axiom-cli/src/web.rs` — 수정 +140 / -305

## 트러블슈팅

### 1. 이번 변경에서 해결한 것

**문제**
변경 - `page_json`과 `element_json`에 똑같이 있던 reducer update JSON 생성을 `reducer_updates_json`으로, 호출 인자 JSON 생성을 `args_json`으로 합쳤습니다. - 테스트에서 반복되던 코드를 helper로 합쳤습니다. - Node 실행과 실패 확인: `run_node` (8곳) - web용 `synthetix.toml` 작성: `write_web_config` (11곳) - 임시 폴더 이름 생성: 기존 `temp_dir` 사용 (14곳)

**원인**
**diff에서 자동으로 판별하지 못했습니다.** (LLM 키가 없어 자동 요약으로 기록됨 — 직접 보완)

**해결**
변경 파일: crates/axiom-cli/src/web.rs

## 커밋

- `f8a1db0` refactor(cli): web.rs의 중복 코드를 공통 함수로 합친다

## 성과 및 배운 점

- 변경 파일 1개, +140 / -305
- 커밋 1개

---

> 자동 생성: PR [lee090626/Tenet#249](https://github.com/lee090626/Tenet/pull/249) · `scripts/devlog.py entry`
