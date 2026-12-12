# 🎬 MVC (영화 추천·커뮤니티 서비스)

![MVClogo](https://github.com/LcsCho/kh12-final5/assets/135007715/b89943d4-1435-46d5-8f1a-efd98bf26032)

KH정보교육원 교육과정 최종 프로젝트로 5인 팀으로 진행했습니다.

- 개발 기간: 2023.11.08 ~ 2023.11.28
- 개발 목적: 영화를 좋아하는 사람들을 위한 영화 추천 서비스 제공, 커뮤니티 형성, 회원들을 기반으로 한 평가 데이터 수집
- 프론트엔드(React): [Project-MVC-React](https://github.com/LcsCho/Project-MVC-React)

### 📌 핵심 구현 (조준희, 조장)

- **영화 추천**: 성별·연령대·선호 장르·계절별·Top10 등 추천 조회를 MyBatis 매퍼(recommend-mapper)로 구현
- **오늘의 추천 자동 갱신**: `@Scheduled`로 매일 자정 평점 2.5 이상·평가 10건 이상 영화 중 10편을 새로 선정
- **관리자·회원 기능**: 관리자 메인 페이지, 영화·배우·회원·리뷰 CRUD(위재민과 분담), 회원 마이페이지(평가·리뷰·찜 목록)
- **팀 운영**: DB 설계, GitHub 저장소·PR 관리, 리스크 관리

### ⚙️ 개발 환경

- 운영체제: Windows 10/11
- 사용 언어: Java, JavaScript, HTML, CSS
- Framework/Library: Spring Boot 2.7 (Spring Framework), MyBatis, Bootstrap
- DB: Oracle
- Tool: Spring Tool Suite, Visual Studio Code, DBeaver
- 배포: Jenkins, AWS (팀원 담당)
- WAS: Apache Tomcat
- Collaboration: GitHub, Notion

### 🧑‍💻 역할 및 담당

- 조준희 (조장)
  - DB 설계, 저장소(GitHub) 관리, 리스크 관리 (구현 내용은 위 '핵심 구현' 참고)
- 김효리
  - UI 설계, 리스크 관리
  - 영화 상세 페이지 내 리뷰 작성, 리뷰 목록
  - 리뷰 목록 페이지 내 영화 정보 출력, 정렬, 좋아요
  - 리뷰 상세 페이지 내 영화 정보 출력, 좋아요, 댓글
- 위재민
  - 플로우 차트 설계, DB 설계
  - 영화·배우·갤러리 등 이미지 CRUD
  - 영화·배우·회원·리뷰 CRUD(조준희와 분담)
  - 영화 평점
  - 영화 검색(최근 검색어, 인기 검색어 포함)
- 장준
  - DB 설계, 플로우 차트 설계
  - 회원가입 시 선호 장르 선택
  - 메인 페이지, 마이페이지 내 영화 목록 스와이퍼
  - 영화 상세 페이지 영화·배우 정보 출력, 영화 찜
  - 관리자 페이지 페이지네이션
- 조주연
  - 리스크 관리, UI 설계
  - 비회원 (회원가입, 로그인, 비밀번호 찾기)
  - 회원 (비밀번호 재설정, 로그아웃, 회원탈퇴)
  - 회원 마이페이지 내 프로필 설정

### ERD 주소
- <https://www.erdcloud.com/d/KBNLWBxvnQvdXvwj3>
