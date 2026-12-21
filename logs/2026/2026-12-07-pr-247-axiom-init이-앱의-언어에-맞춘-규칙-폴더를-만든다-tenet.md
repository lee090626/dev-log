---
project: lee090626/Tenet
source: https://github.com/lee090626/Tenet/pull/247
date: 2026-12-07
pr: 247
author: lee090626
tags: [Rust]
generated: auto
merged_at: 2026-12-07T03:30:24Z
---

# axiom init이 앱의 언어에 맞춘 규칙 폴더를 만든다

## 개요

lee090626/Tenet의 변경입니다. 파일 9개 (+435/-0), 커밋 2개. 아래 '문제'는 PR 본문에서 그대로 발췌했습니다.

## 주요 기능 / 변경 사항

- feat(cli): axiom init이 앱의 언어에 맞춘 규칙 폴더를 만든다
- fix(cli): init은 링크 폴더와 특수 문자 이름을 거부하고 emit 설정은 build에서만 쓴다

## 사용 기술

`Rust`

## 변경 파일

- `crates/axiom-cli/src/init.rs` — 추가 +206 / -0
- `crates/axiom-cli/tests/init_project.rs` — 추가 +175 / -0
- `crates/axiom-cli/src/main.rs` — 수정 +15 / -0
- `docs/writing-specs.md` — 수정 +12 / -0
- `crates/axiom-project/src/lib.rs` — 수정 +11 / -0
- `CHANGELOG.md` — 수정 +7 / -0
- `docs/setup.md` — 수정 +4 / -0
- `README.md` — 수정 +3 / -0
- `crates/axiom-cli/src/web.rs` — 수정 +2 / -0

## 트러블슈팅

### 1. 이번 변경에서 해결한 것

**문제**
feat(cli): axiom init이 앱의 언어에 맞춘 규칙 폴더를 만든다** - **fix(cli): init은 링크 폴더와 특수 문자 이름을 거부하고 emit 설정은 build에서만 쓴다**

**원인**
**diff에서 자동으로 판별하지 못했습니다.** (LLM 키가 없어 자동 요약으로 기록됨 — 직접 보완)

**해결**
변경 파일: CHANGELOG.md, README.md, crates/axiom-cli/src/init.rs, crates/axiom-cli/src/main.rs, crates/axiom-cli/src/web.rs, crates/axiom-cli/tests/init_project.rs

## 커밋

- `1ffd8f5` feat(cli): axiom init이 앱의 언어에 맞춘 규칙 폴더를 만든다
- `c20aaee` fix(cli): init은 링크 폴더와 특수 문자 이름을 거부하고 emit 설정은 build에서만 쓴다

## 성과 및 배운 점

- 변경 파일 9개, +435 / -0
- 커밋 2개

---

> 자동 생성: PR [lee090626/Tenet#247](https://github.com/lee090626/Tenet/pull/247) · `scripts/devlog.py entry`
