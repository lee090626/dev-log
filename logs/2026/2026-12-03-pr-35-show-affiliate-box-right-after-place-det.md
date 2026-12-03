---
project: lee090626/travel-discovery
source: https://github.com/lee090626/travel-discovery/pull/35
date: 2026-12-03
pr: 35
author: lee090626
tags: [React]
generated: auto
merged_at: 2026-12-03T06:16:07Z
---

# Show affiliate box right after place details

## 개요

lee090626/travel-discovery의 변경입니다. 파일 1개 (+1/-1), 커밋 1개. 아래 '문제'는 PR 본문에서 그대로 발췌했습니다.

## 주요 기능 / 변경 사항

- Show affiliate box right after place details

## 사용 기술

`React`

## 변경 파일

- `app/places/[id]/page.tsx` — 수정 +1 / -1

## 트러블슈팅

### 1. 이번 변경에서 해결한 것

**문제**
Moves `AffiliateLink` on place pages from the very bottom (below related places) to right after the facts/FAQ, before the planning note, so readers see it while deciding to visit.

**원인**
**diff에서 자동으로 판별하지 못했습니다.** (LLM 키가 없어 자동 요약으로 기록됨 — 직접 보완)

**해결**
변경 파일: app/places/[id]/page.tsx

## 커밋

- `3edabf8` Show affiliate box right after place details

## 성과 및 배운 점

- 변경 파일 1개, +1 / -1
- 커밋 1개

---

> 자동 생성: PR [lee090626/travel-discovery#35](https://github.com/lee090626/travel-discovery/pull/35) · `scripts/devlog.py entry`
