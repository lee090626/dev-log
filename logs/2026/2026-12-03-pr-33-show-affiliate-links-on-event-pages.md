---
project: lee090626/travel-discovery
source: https://github.com/lee090626/travel-discovery/pull/33
date: 2026-12-03
pr: 33
author: lee090626
tags: [React]
generated: auto
merged_at: 2026-12-03T05:25:11Z
---

# Show affiliate links on event pages

## 개요

lee090626/travel-discovery의 변경입니다. 파일 2개 (+4/-2), 커밋 1개. 아래 '문제'는 PR 본문에서 그대로 발췌했습니다.

## 주요 기능 / 변경 사항

- Show affiliate links on event pages

## 사용 기술

`React`

## 변경 파일

- `app/events/[month]/page.tsx` — 수정 +2 / -1
- `app/events/page.tsx` — 수정 +2 / -1

## 트러블슈팅

### 1. 이번 변경에서 해결한 것

**문제**
Adds the existing `AffiliateLink` box to `/events` (between this-weekend and next-month lists) and `/events/[month]` (below the intro). Event pages are national, so the box shows the default stay link and rental link only.

**원인**
**diff에서 자동으로 판별하지 못했습니다.** (LLM 키가 없어 자동 요약으로 기록됨 — 직접 보완)

**해결**
변경 파일: app/events/[month]/page.tsx, app/events/page.tsx

## 커밋

- `113d065` Show affiliate links on event pages

## 성과 및 배운 점

- 변경 파일 2개, +4 / -2
- 커밋 1개

---

> 자동 생성: PR [lee090626/travel-discovery#33](https://github.com/lee090626/travel-discovery/pull/33) · `scripts/devlog.py entry`
