---
project: lee090626/travel-discovery
source: https://github.com/lee090626/travel-discovery/pull/36
date: 2026-12-03
pr: 36
author: lee090626
tags: [React]
generated: auto
merged_at: 2026-12-03T06:23:00Z
---

# Show affiliate box on region theme and collection pages

## 개요

lee090626/travel-discovery의 변경입니다. 파일 2개 (+4/-2), 커밋 1개. 아래 '문제'는 PR 본문에서 그대로 발췌했습니다.

## 주요 기능 / 변경 사항

- Show affiliate box on region theme and collection pages

## 사용 기술

`React`

## 변경 파일

- `app/collections/[slug]/page.tsx` — 수정 +2 / -1
- `app/regions/[region]/[theme]/page.tsx` — 수정 +2 / -1

## 트러블슈팅

### 1. 이번 변경에서 해결한 것

**문제**
Adds the existing region `AffiliateLink` (stay, tour, rental) below the list on `/regions/[region]/[theme]` and `/collections/[slug]`. Collections are single-region, so the first item's region is used.

**원인**
**diff에서 자동으로 판별하지 못했습니다.** (LLM 키가 없어 자동 요약으로 기록됨 — 직접 보완)

**해결**
변경 파일: app/collections/[slug]/page.tsx, app/regions/[region]/[theme]/page.tsx

## 커밋

- `89490ad` Show affiliate box on region theme and collection pages

## 성과 및 배운 점

- 변경 파일 2개, +4 / -2
- 커밋 1개

---

> 자동 생성: PR [lee090626/travel-discovery#36](https://github.com/lee090626/travel-discovery/pull/36) · `scripts/devlog.py entry`
