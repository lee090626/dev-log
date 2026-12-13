---
project: lee090626/synthetix
source: https://github.com/lee090626/synthetix/pull/259
date: 2026-12-12
pr: 259
author: lee090626
tags: [GitHub Actions, Rust]
generated: auto
merged_at: 2026-12-12T13:17:11Z
---

# Z3를 체크섬으로 고정한 사용자 캐시로 받고, macOS target이 계속 커지지 않게 한다

## 개요

lee090626/synthetix의 변경입니다. 파일 7개 (+459/-1541), 커밋 1개. 아래 '문제'는 PR 본문에서 그대로 발췌했습니다.

## 주요 기능 / 변경 사항

- perf(build): Z3를 체크섬으로 고정해 사용자 캐시에 한 벌만 두고, macOS 빌드 폴더가 계속 커지지 않게 한다

## 사용 기술

`GitHub Actions` · `Rust`

## 변경 파일

- `Cargo.lock` — 수정 +135 / -1528
- `crates/axiom-verify/build.rs` — 추가 +299 / -0
- `.cargo/config.toml` — 수정 +12 / -0
- `crates/axiom-verify/Cargo.toml` — 수정 +7 / -3
- `docs/setup.md` — 수정 +6 / -3
- `.github/workflows/release.yml` — 수정 +0 / -4
- `.github/workflows/ci.yml` — 수정 +0 / -3

## 트러블슈팅

### 1. 이번 변경에서 해결한 것

**문제**
Why 빌드 속도와 디스크 사용량을 줄인다. 처음부터 빌드하는 시간의 대부분(약 45초 중)이 Z3를 받기 위한 reqwest/tokio/rustls 컴파일과 다운로드였고, Z3(110MB)가 빌드 설정마다 target 안에 새로 쌓였다(이 저장소 target에만 10벌). 다운로드 파일은 체크섬 확인도 없었다(premortem C7). 또 macOS에서는 디버그 정보를 담은 `.o` 파일이 수정할 때마다 약 1,470개씩 `target/debug/deps`에 남아 14GB까지 커졌다.

**원인**
**diff에서 자동으로 판별하지 못했습니다.** (LLM 키가 없어 자동 요약으로 기록됨 — 직접 보완)

**해결**
변경 파일: .cargo/config.toml, .github/workflows/ci.yml, .github/workflows/release.yml, Cargo.lock, crates/axiom-verify/Cargo.toml, crates/axiom-verify/build.rs

## 커밋

- `8dca228` perf(build): Z3를 체크섬으로 고정해 사용자 캐시에 한 벌만 두고, macOS 빌드 폴더가 계속 커지지 않게 한다

## 성과 및 배운 점

- 변경 파일 7개, +459 / -1541
- 커밋 1개

---

> 자동 생성: PR [lee090626/synthetix#259](https://github.com/lee090626/synthetix/pull/259) · `scripts/devlog.py entry`
