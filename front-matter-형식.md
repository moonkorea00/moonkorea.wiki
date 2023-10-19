- 발행 포스트는 `src/_posts` 디렉토리에서 관리

&emsp;&emsp;예) src/_posts/React-블로그-성능-측정하고-개선하기.md

- 필드 정보

| 필드 | 타입 | 필수 여부 | 설명 |
| -------- | -------- | -------- | -------- |
| title | String | Required | 포스트 제목 |
| category | String | Required | 포스트 카테고리 |
| excerpt | String | Required | 검색 엔진에 표시될 meta description |
| description | String | Required | 포스트의 한 줄 요약 |
| tags | Comma-separated string list | Required | 포스트 태그 |
| date | Date(YYYY-MM-DD) | Required | 포스트 발행 날짜 |

<br>

- .md 파일 예시

```yaml
---
title: '블로그 성능 측정하고 개선하기' # required
category: '리액트' # required
excerpt: 'NextJS 프레임워크가 여러 도구와 기능들로 다양한 최적화 작업을 대신해 주지만 구글 lighthouse와 서버에서 넘어오는 리소스들을 살펴보면서 블로그의 성능을 개선할 수 있는 부분들을 살펴보겠습니다.' # required
description: '구글 lighthouse의 평가 메트릭들을 보고 개선할 수 있는 부분 살펴보기' # required
tags: 'Google Lighthouse, webM, 지연 로딩' # required
date: '2023-03-25' # required
---

> lighthouse는 로컬 브라우저 환경(브라우저 익스텐션 등)과 네트워크 상태에 따라 측정 결과가 다를 수 있습니다.

&emsp;NextJS 프레임워크가 여러 도구와 기능들로 다양한 최적화 작업을 대신해 주지만 구글 lighthouse와 서버에서 넘어오는 리소스들을 살펴보면서 블로그의 성능을 개선할 수 있는 부분들을 살펴보겠습니다.

## 정적 리소스 크기

&#9432;&emsp;개선 사항 : 정적 파일 용량 개선

&emsp;서버에서 gif 파일을 전달받는 블로그 포스트 페이지의 성능 섹션부터 확인해 보겠습니다. 개선 사항으로 비디오 포맷의 사용을 권장하고 있습니다.
```

<br>

<p align="center">
<a href="https://github.com/moonkorea00/moonkorea/wiki/moonkorea-%EA%B0%9C%EB%B0%9C-%EB%B8%94%EB%A1%9C%EA%B7%B8-Wiki" rel="noopener">Wiki 목록으로 가기</a>
</p>