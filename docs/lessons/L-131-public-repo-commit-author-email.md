---
id: L-131
title: 공개 저장소는 파일만이 아니라 커밋 작성자 주소도 공개된다. 푸시 전 점검에 git 기록을 넣는다
type: pitfall
tags: [security, privacy, verification]
confidence: 확인
reuse: high
date: 2026-12-08
---

# L-131 공개 저장소는 파일만이 아니라 커밋 작성자 주소도 공개된다. 푸시 전 점검에 git 기록을 넣는다

**상황/증상:** 공개 전 민감정보 점검이 매번 0건이었는데, 커밋 25개의 작성자에 개인 메일 주소가 남아 있었다.

**원인(확인):** 첫 커밋만 GitHub 가림 주소로 만들었다. 이후 저장소를 새로 클론할 때마다 컴퓨터의 기본 git 주소가 쓰였다. 점검 도구는 파일 내용만 보고 git 기록은 보지 않았다.

**해결/방법:** ① 클론 직후 `git config user.email <가림 주소>`. ② 점검 도구가 `git log --all --format='%ae%n%ce'`와 설정 주소를 함께 검사해 가림 주소가 아니면 실패한다. ③ GitHub 설정의 "Keep my email addresses private"와 "Block command line pushes that expose my email"을 켜면 서버가 막는다(계정 주인이 설정). ④ 이미 올라갔으면 `git filter-branch --env-filter`로 작성자·커미터만 바꾸고 파일 트리가 같은지 확인한 뒤 `--force-with-lease`로 올린다. 백업 묶음은 만든 뒤 파일이 실제로 있는지 확인한다.

**한계:** 강제 푸시 뒤에도 옛 커밋은 해시를 알면 한동안 조회된다(확인). 완전히 지우려면 GitHub 지원에 요청해야 하고, 이미 복제해 간 사본은 되돌릴 수 없다.

**일반화:** 공개 전 점검 대상은 "올리는 파일"이 아니라 "공개되는 모든 것"(기록, 작성자, 태그, 첨부)이다.

**근거:** 저장소 기록, 재작성 후 GitHub API 조회(2026-12-08).

**관련:** L-105
