# 3팀 프로젝트
## 영화예매사이트

## 기능 정의

1. 예매 - 5
  - 영화관 정보 
class: CinemaVO(name, location) 
       CinemaDAO(selectCinema)
       CinemaService
       CinemaController
sql: Cinema.xml

  - 영화 정보
class: MovieVO(title, genre, type, grade, avg, synop, director, actor, time, startdate(개봉일)) 
       MovieDAO(selectTheater)
       MovieService
       MovieController
sql: Movie.xml

  - 상영관 정보
class: TheaterVO(cinemaid, theaterid, theaterno, 좌석수,) 
       TheaterDAO(selectTheater)
       TheaterService
       TheaterController
sql: Theater.xml

  - 좌석 정보 //없어도 될 것 같은 느낌적인 느낌
class: seatVO(seatno, theaterid, seatrev)
       seatDAO(selectTheater)
       seatService
       seatController
sql: seat.xml

  -  예매, 취소, 변경
class: RevMovieVo(revno, cinemaname, movietitle, theaterno, seatno, userno)
       RevMovieDAO()
       RevMovieService
       RevMovieController
sql: RevMovie.xml

  - 상영일정
class: ScheduleVO(Scheduledate(2016/09/22/16:00), movietitle, cinemaid, emptyseats,

  - 결제(구현x라 가격만 보여줌, 마일리지 적용)

2. 영화 - 3
  - 현재상영작 조회(예매순, 평점순), 예매하기, 상세보기
3. 이벤트 게시판 - 2
  - 조회
4. 스낵바 - 4
  - 스낵바 조회, 구매, 취소
5. 회원  - 3
  - 가입 및 로그인(네이버 아이디로 가입,로그인), 정보 조회(마일리지), 수정, 탈퇴
6. 영화관 정보 조회 - 1
7. 영화 추천 기능 - 3
  - 추천(사용자 정보 조회 && 영화 정보 조회)


## 필요 기술
### 1. 예매부분 조회, 변경, 예매, 취소 - 5
* sql
* java(Spring)
* HTML5

### 2. 영화(상영작 조회, 예매하기로 가기, 상세보기) - 3
* sql
* java(Spring)
* HTML5

### 3. 이벤트 게시판(조회, 상세보기) - 2
* sql
* java(Spring)
* HTML5

### 4. 스낵바 (조회, 구매, 취소) - 4
* sql
* java(Spring)
* HTML5

### 5. 회원 (가입, 정보 조회, 수정, 탈퇴) - 3
* sql
* java(Spring)
* HTML5
* 네이버 회원가입 및 로그인 api

### 6. 영화관 정보 조회 - 1
* sql
* java(Spring)
* HTML5

### 7. 영화 추천 기능 - 3
* sql
* java(Spring)
* HTML5