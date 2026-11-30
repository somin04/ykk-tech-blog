# ykk-tech-blog

영크크 팀의 오픈소프트웨어플랫폼 기술 블로그입니다.

## 블로그 소개

2026학년도 2학기 오픈소프트웨어플랫폼 팀 프로젝트의 기술 블로그입니다.
Flask와 Firebase를 활용한 웹 애플리케이션 개발 과정에서 다룬 기술적 개념, 개발 환경 설정 및 기능 구현 방법을 총 5편의 글로 정리합니다.

- [기술 블로그 바로가기](https://somin04.github.io/ykk-tech-blog/)
- [팀 프로젝트 GitHub Repository](https://github.com/nyamic/2026_osp_project_YKK)

## 기술 블로그 목록

### 1. Flask의 request.args, request.form, request.files는 어떻게 다를까?

- 유형: Concept
- 내용: Flask에서 URL의 쿼리 문자열, 일반 폼 데이터, 업로드 파일을 처리하는 방법을 설명한다. 팀 프로젝트에서 사용한 코드를 바탕으로 request.args, request.form, request.files의 차이를 정리한다.
- [게시글 바로가기](https://somin04.github.io/ykk-tech-blog/concept.html)

### 2. Windows에서 영크크 프로젝트의 Flask·Firebase 실행 환경 설정하기

- 유형: Guide
- 내용: Windows에서 팀 프로젝트를 실행하기 위한 환경 설정 방법을 설명한다. Python 가상환경 생성, 패키지 설치, Firebase 연결 및 읽기·쓰기 테스트, Flask 서버 실행 과정을 단계별로 정리한다.
- [게시글 바로가기](https://somin04.github.io/ykk-tech-blog/guide.html)

### 3. Flask에서 CSS가 적용되지 않을 때 url_for('static') 경로 확인하기

- 유형: Tip / Debugging
- 내용: Flask 리뷰 목록 페이지에서 CSS가 적용되지 않던 문제를 다뤘다. 브라우저 개발자 도구의 Network 탭에서 `review_list.css`의 404 상태를 확인해 원인을 찾아 해결하는 과정을 정리했다.
- [게시글 바로가기](https://somin04.github.io/ykk-tech-blog/tip_debugging.html)
  
### 4. 무료나눔 기능: 등록부터 '나눔받기' 신청까지 어떻게 동작할까?

- 유형: Explanation
- 내용: 팀 프로젝트의 대표 기능인 무료나눔의 동작 흐름을 설명한다. 나눔 물품 등록 시 입력값 검증과 Firebase 저장, 상세 페이지의 남은 수량 계산, '나눔받기' 신청 시 작성자 본인·중복·수량 초과를 서버에서 검사해 신청자를 저장하는 과정을 코드와 함께 정리한다.
- [게시글 바로가기](https://somin04.github.io/ykk-tech-blog/explanation-1.html)

### 5. 좋아요와 위시리스트: 사용자별 찜 목록은 어떻게 저장될까?

- 유형: Explanation
- 내용: 상품 목록의 하트 버튼과 위시리스트 페이지가 동작하는 방식을 설명한다. 사용자별 좋아요 데이터 구조 설계, fetch와 JSON 응답을 이용한 하트 상태 저장, 좋아요 수 집계와 '찜 많은 순' 정렬, 찜한 상품만 모아 보여주는 위시리스트 구현 과정을 정리한다.
- [게시글 바로가기](https://somin04.github.io/ykk-tech-blog/explanation-2.html)

## 개발 환경

- Python
- Flask
- Firebase Realtime Database
- HTML, CSS, JavaScript
- Git, GitHub

## 기술 블로그 게시 환경

- Markdown
- GitHub Pages
- Jekyll
