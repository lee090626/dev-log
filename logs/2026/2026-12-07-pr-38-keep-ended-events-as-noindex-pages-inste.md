---
project: lee090626/travel-discovery
source: https://github.com/lee090626/travel-discovery/pull/38
date: 2026-12-07
pr: 38
author: lee090626
tags: [React, TypeScript]
generated: auto
merged_at: 2026-12-07T01:07:17Z
---

# Keep ended events as noindex pages instead of 404

## 개요

lee090626/travel-discovery의 변경입니다. 파일 3개 (+47/-11), 커밋 1개. 아래 '문제'는 PR 본문에서 그대로 발췌했습니다.

## 주요 기능 / 변경 사항

- Keep ended events as noindex pages instead of 404

## 사용 기술

`React` · `TypeScript`

## 변경 파일

- `app/places/[id]/page.tsx` — 수정 +21 / -7
- `lib/travel.ts` — 수정 +17 / -3
- `lib/travel.test.ts` — 수정 +9 / -1

## 트러블슈팅

### 1. 이번 변경에서 해결한 것

**문제**
네이버 서치어드바이저 '접근 불가한 페이지'에 /places/3113265 (종료된 행사)가 잡힌 문제 수정.

**원인**
**diff에서 자동으로 판별하지 못했습니다.** (LLM 키가 없어 자동 요약으로 기록됨 — 직접 보완)

**해결**
변경 파일: app/places/[id]/page.tsx, lib/travel.test.ts, lib/travel.ts

## 커밋

- `b53b08d` Keep ended events as noindex pages instead of 404

## 성과 및 배운 점

- 변경 파일 3개, +47 / -11
- 커밋 1개

---

> 자동 생성: PR [lee090626/travel-discovery#38](https://github.com/lee090626/travel-discovery/pull/38) · `scripts/devlog.py entry`
