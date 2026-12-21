---
project: lee090626/synthetix
source: https://github.com/lee090626/synthetix/pull/264
date: 2026-12-21
pr: 264
author: lee090626
tags: [Python, JavaScript, Shell, Rust]
generated: auto
merged_at: 2026-12-21T01:38:33Z
---

# README 정리와 README 사실 검사

## 개요

lee090626/synthetix의 변경입니다. 파일 22개 (+1767/-117), 커밋 2개. 아래 '문제'는 PR 본문에서 그대로 발췌했습니다.

## 주요 기능 / 변경 사항

- docs: 포트폴리오용 README 정리, 한국어판과 에이전트 실험 추가
- test: README 사실을 원본과 대조하고 크레이트 경계 테스트를 커밋

## 사용 기술

`Python` · `JavaScript` · `Shell` · `Rust`

## 변경 파일

- `README.md` — 수정 +175 / -117
- `README.ko.md` — 추가 +213 / -0
- `benchmarks/agent-eval/round1/oracle.py` — 추가 +192 / -0
- `crates/axiom-cli/tests/readme_facts.rs` — 추가 +140 / -0
- `benchmarks/agent-eval/round1/runs/js-haiku.js` — 추가 +122 / -0
- `benchmarks/agent-eval/round1/tasks.md` — 추가 +122 / -0
- `crates/axiom-cli/tests/crate_boundaries.rs` — 추가 +108 / -0
- `benchmarks/agent-eval/round1/runs/ax-haiku.ax` — 추가 +99 / -0
- `benchmarks/agent-eval/round1/runs/js-sonnet.js` — 추가 +96 / -0
- `benchmarks/agent-eval/round1/runs/ax-sonnet.ax` — 추가 +79 / -0

## 트러블슈팅

### 1. 이번 변경에서 해결한 것

**문제**
README를 포트폴리오용으로 다시 썼다: 30초 예시, 동작 원리, 증명/테스트 범위 표, 에이전트 실험, 만든 과정, 배운 것. - `README.ko.md`(한국어판)를 추가했다. - `benchmarks/agent-eval`: 코딩 에이전트가 JS 직접 작성과 `.ax` 빌드 중 어느 쪽이 돈 계산을 더 정확히 쓰는지 본 실험(과제, 오라클, 실행 결과, 채점기, `run.sh`)을 추가했다. - `crates/axiom-cli/tests/readme_facts.rs`: 두 README의 릴리스 버전, 링크 대상(git-ignore된 파일 금지), 크레이트 목록, 실험 케이스 수를 CHANGELOG, git 파일 목록, `crates/`, 실험 기록과 대조한다. - `crates/axiom-cli/tests/crate_boundaries.rs`: 로컬 exclude 때문에 커밋되지 않아 CI에서 돌지 않던 의존 방향 테스트를 커밋했다.

**원인**
**diff에서 자동으로 판별하지 못했습니다.** (LLM 키가 없어 자동 요약으로 기록됨 — 직접 보완)

**해결**
변경 파일: README.ko.md, README.md, benchmarks/agent-eval/README.md, benchmarks/agent-eval/round1/oracle.py, benchmarks/agent-eval/round1/reference.ax, benchmarks/agent-eval/round1/runs/ax-haiku.ax

## 커밋

- `5a31cbb` docs: 포트폴리오용 README 정리, 한국어판과 에이전트 실험 추가
- `16ded79` test: README 사실을 원본과 대조하고 크레이트 경계 테스트를 커밋

## 성과 및 배운 점

- 변경 파일 22개, +1767 / -117
- 커밋 2개

---

> 자동 생성: PR [lee090626/synthetix#264](https://github.com/lee090626/synthetix/pull/264) · `scripts/devlog.py entry`
