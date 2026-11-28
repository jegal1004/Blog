# AI 빌더 로그 · jegal1004.github.io

하재용(@jegal1004)의 개인 기술 블로그입니다.
AI 에이전트·자동화, AI 숏폼 워크플로우, 데이터·백테스트 연구를 직접 만들어 보며 남기는 기록을 담습니다.

- 사이트 주소: <https://jegal1004.github.io> (저장소를 만들고 Pages를 켜면 열립니다)
- 테마: [minima](https://github.com/jekyll/minima) (GitHub Pages 기본 지원)
- 빌드: 추가 GitHub Actions 없이 GitHub Pages 의 기본 Jekyll 빌드로 배포

> 이 폴더는 `jegal1004/blog` 저장소 안에 준비해 둔 사본입니다(2026-11-28). 파일 구성은 배포할 때 그대로 옮기면 되도록 원래 사이트 저장소와 같게 두었고, 아래 **「이 폴더를 GitHub Pages로 배포하기」** 순서만 따라가면 사이트가 됩니다.

## 구조

```text
GitHub/                       # (배포 시에는 jegal1004.github.io 저장소의 루트)
├── _config.yml                 # 사이트 제목·저자·URL·플러그인 설정
├── _layouts/home.html          # 홈(최근 글 목록) 레이아웃 — 한국어 라벨
├── _posts/
│   └── 2026-11-28-ai-builder-log-start.md   # 첫 글
├── assets/main.scss            # 테마 색·타이포그래피 조정
├── index.md                    # 홈 소개 + 최근 글 목록
├── about.md                    # 개인 소개 · AI시대 생존 스터디 연결
├── 404.md                      # 404 페이지
├── Gemfile                     # github-pages gem (로컬 미리보기용)
└── .gitignore
```

## 글 쓰기

`_posts/` 에 `YYYY-MM-DD-제목-슬러그.md` 형식으로 파일을 추가합니다.

```markdown
---
layout: post
title: "글 제목"
date: 2026-12-01 09:00:00 +0900
categories: [에이전트]
tags: [Claude, MCP, 자동화]
description: 목록과 검색 결과에 보일 한 줄 요약
---

본문
```

- `description` 을 넣으면 홈 목록과 검색 미리보기에 그 문장이 쓰입니다.
- 파일명의 날짜가 글이 게시되는 날짜이며, 오늘보다 미래 날짜면 빌드에서 빠집니다.

## 로컬에서 미리 보기

Ruby 2.7~3.2 가 설치된 환경에서 (github-pages gem 기준):

```bash
bundle install
bundle exec jekyll serve
# http://127.0.0.1:4000
```

## 이 폴더를 GitHub Pages로 배포하기

GitHub Pages 는 한 저장소의 **루트(`/`)** 또는 **`/docs` 폴더**만 공개합니다. `blog/GitHub/` 처럼 임의의 하위 폴더를 그대로 공개할 수는 없으므로, 아래 둘 중 하나를 고르면 됩니다.

### 방법 A — `jegal1004.github.io` 저장소를 만들어 그 루트에 두기 (권장)

주소가 `https://jegal1004.github.io` 로 짧아지고, 사용자 사이트로 인식되어 설정이 단순합니다.

1. <https://github.com/new> 에서 저장소 이름 **`jegal1004.github.io`**, 공개(Public), **빈 저장소**(README·.gitignore·license 체크 해제)로 만듭니다.
2. 이 폴더의 파일 전체를 그 저장소 루트로 복사해 커밋합니다. (`GitHub/` 안에는 `.git` 이 없으므로 그대로 복사해도 됩니다.)

   ```bash
   git clone https://github.com/jegal1004/jegal1004.github.io.git
   cp -R blog/GitHub/. jegal1004.github.io/
   cd jegal1004.github.io
   git add -A
   git commit -m "feat: GitHub Pages 블로그 초기 세팅 (minima 테마, 소개·첫 글·404)"
   git push -u origin main
   ```

3. 저장소 **Settings → Pages → Build and deployment** 에서 Source 를 `Deploy from a branch`, Branch `main`, 폴더 `/ (root)` 로 저장합니다.
4. 1~2분 뒤 <https://jegal1004.github.io> 가 열립니다. 첫 빌드는 Actions 탭의 `pages build and deployment` 로그에서 확인할 수 있습니다.

`_config.yml` 의 `url` 은 이미 `https://jegal1004.github.io`, `baseurl` 은 빈 값이라 주소를 고칠 필요가 없습니다.
같은 과정을 스크립트로 해 두었습니다 — `github/push-jegal1004-blog.sh` (저장소가 없으면 안내만 하고 멈춥니다).

### 방법 B — 이 `blog` 저장소에서 공개하기

이 저장소의 Pages 로 열면 주소가 `https://jegal1004.github.io/blog/...` 처럼 한 단계 깊어집니다.

1. Jekyll 소스를 `docs/` 로 옮깁니다. (루트로 옮기면 `네이버/`, `티스토리/` 폴더의 문서까지 Jekyll 이 페이지로 읽어 들입니다.)

   ```bash
   git mv GitHub docs
   ```

2. `docs/_config.yml` 에 `baseurl: "/blog"` 를 추가합니다.
3. 저장소 **Settings → Pages** 에서 Source `Deploy from a branch`, Branch `main`, 폴더 **`/docs`** 로 저장합니다.

방법 A와 B를 동시에 켜면 같은 글이 두 주소에 생기므로, 한쪽만 켜 두세요.

## 관련 저장소

- [AI시대 생존 스터디](https://github.com/jegal1004/ai-survival-study) — 창원·김해·부산 소규모 AI 모임 커리큘럼과 회차 기록
- [Blog](https://github.com/jegal1004/Blog) — 네이버·티스토리 블로그 자료를 함께 모아 둔 저장소 (이 폴더의 상위)
