---
project: lee090626/Tenet
source: https://github.com/lee090626/Tenet/pull/251
date: 2026-12-07
pr: 251
author: lee090626
tags: [Rust]
generated: auto
merged_at: 2026-12-07T06:08:06Z
---

# 호출을 펼칠 때 let·for 이름이 인자를 가리거나 붙잡지 않게 함

## 개요

lee090626/Tenet의 변경입니다. 파일 3개 (+252/-7), 커밋 3개. 아래 '문제'는 PR 본문에서 그대로 발췌했습니다.

## 주요 기능 / 변경 사항

- fix(project): 호출을 펼칠 때 let·for 이름이 인자를 가리거나 붙잡지 않게 한다
- docs: 호출 펼침 수정을 변경 로그에 적는다
- fix(project): 펼친 본문이 읽지 않는 매개변수의 인자 때문에 이름을 바꾸지 않는다

## 사용 기술

`Rust`

## 변경 파일

- `crates/axiom-project/src/lib.rs` — 수정 +175 / -7
- `crates/axiom-cli/tests/module_imports.rs` — 수정 +71 / -0
- `CHANGELOG.md` — 수정 +6 / -0

## 트러블슈팅

### 1. 이번 변경에서 해결한 것

**문제**
문제 다른 파일의 규칙을 호출하면 그 규칙 본문에 호출한 쪽의 인자를 넣어 펼칩니다(`substitute`). 이 과정에 세 가지 문제가 있었고, 모두 main에서 재현됩니다.

**원인**
**diff에서 자동으로 판별하지 못했습니다.** (LLM 키가 없어 자동 요약으로 기록됨 — 직접 보완)

**해결**
변경 파일: CHANGELOG.md, crates/axiom-cli/tests/module_imports.rs, crates/axiom-project/src/lib.rs

## 커밋

- `ce67c29` fix(project): 호출을 펼칠 때 let·for 이름이 인자를 가리거나 붙잡지 않게 한다
- `b08fa18` docs: 호출 펼침 수정을 변경 로그에 적는다
- `d2d2f87` fix(project): 펼친 본문이 읽지 않는 매개변수의 인자 때문에 이름을 바꾸지 않는다

## 성과 및 배운 점

- 변경 파일 3개, +252 / -7
- 커밋 3개

---

> 자동 생성: PR [lee090626/Tenet#251](https://github.com/lee090626/Tenet/pull/251) · `scripts/devlog.py entry`
