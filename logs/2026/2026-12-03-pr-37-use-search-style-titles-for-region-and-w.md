---
project: lee090626/travel-discovery
source: https://github.com/lee090626/travel-discovery/pull/37
date: 2026-12-03
pr: 37
author: lee090626
tags: [React]
generated: auto
merged_at: 2026-12-03T07:44:20Z
---

# Use search-style titles for region and weekend event pages

## 개요

lee090626/travel-discovery의 변경입니다. 파일 2개 (+10/-7), 커밋 1개. 아래 '문제'는 PR 본문에서 그대로 발췌했습니다.

## 주요 기능 / 변경 사항

- Use search-style titles for region and weekend event pages

## 사용 기술

`React`

## 변경 파일

- `app/events/page.tsx` — 수정 +9 / -6
- `app/regions/[region]/page.tsx` — 수정 +1 / -1

## 트러블슈팅

### 1. 이번 변경에서 해결한 것

**문제**
Titles now match what people type into search: - `/regions/[region]`: "부산 여행지" → "부산 가볼만한 곳 · 여행지 추천" - `/events`: "이번 주말 축제·행사" → "이번 주말 축제 (12월 5일–12월 6일) · 전국 행사 일정" (dates from the build day; the site rebuilds daily)

**원인**
**diff에서 자동으로 판별하지 못했습니다.** (LLM 키가 없어 자동 요약으로 기록됨 — 직접 보완)

**해결**
변경 파일: app/events/page.tsx, app/regions/[region]/page.tsx

## 커밋

- `e48bd8b` Use search-style titles for region and weekend event pages

## 성과 및 배운 점

- 변경 파일 2개, +10 / -7
- 커밋 1개

---

> 자동 생성: PR [lee090626/travel-discovery#37](https://github.com/lee090626/travel-discovery/pull/37) · `scripts/devlog.py entry`
