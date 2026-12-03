---
project: lee090626/travel-discovery
source: https://github.com/lee090626/travel-discovery/pull/34
date: 2026-12-03
pr: 34
author: lee090626
tags: [React]
generated: auto
merged_at: 2026-12-03T05:59:20Z
---

# Link region stays on event pages

## 개요

lee090626/travel-discovery의 변경입니다. 파일 3개 (+22/-6), 커밋 2개. 아래 '문제'는 PR 본문에서 그대로 발췌했습니다.

## 주요 기능 / 변경 사항

- Link region stays on event pages
- Use stable keys in gallery and breadcrumbs

## 사용 기술

`React`

## 변경 파일

- `components/travel-ui.tsx` — 수정 +17 / -4
- `app/events/page.tsx` — 수정 +3 / -1
- `app/events/[month]/page.tsx` — 수정 +2 / -1

## 트러블슈팅

### 1. 이번 변경에서 해결한 것

**문제**
Adds per-region stay links (existing 3ha.in region links) to event pages: - `/events`: under this-weekend list, one link per region with weekend events. - `/events/[month]`: under each region group.

**원인**
**diff에서 자동으로 판별하지 못했습니다.** (LLM 키가 없어 자동 요약으로 기록됨 — 직접 보완)

**해결**
변경 파일: app/events/[month]/page.tsx, app/events/page.tsx, components/travel-ui.tsx

## 커밋

- `d0c1685` Link region stays on event pages
- `12d06ee` Use stable keys in gallery and breadcrumbs

## 성과 및 배운 점

- 변경 파일 3개, +22 / -6
- 커밋 2개

---

> 자동 생성: PR [lee090626/travel-discovery#34](https://github.com/lee090626/travel-discovery/pull/34) · `scripts/devlog.py entry`
