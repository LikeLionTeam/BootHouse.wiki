- user

| **기능**     | **http 메서드** | **URI**                       |
|------------|--------------|-------------------------------|
| 회원가입       | GET          | /users/create                 |
| 회원가입       | POST         | /users/create                 |
| 회원가입_이메일인증 | POST         | /users/send-verification-code |
| 로그인        | GET          | /login                        |
| 로그인        | POST         | /login                        |
| 로그아웃       | POST         | /logout                       |

- myPage

| **기능**     | **http 메서드** | **URI**               |
|------------|--------------|-----------------------|
| 마이페이지      | GET          | /myPage               |
| user 정보 수정 | GET          | /users/{id}/edit      |
| user 정보 수정 | POST         | /users/{id}/edit      |
| user 상태 인증 | GET          | /userAuth/{id}/upload |
| user 상태 인증 | POST         | /userAuth/{id}/upload |

- 관리자

| **기능**       | **http 메서드** | **URI**                |
|--------------|--------------|------------------------|
| 관리자 유저 인증    | GET          | /userAuth/list         |
| 유저 인증 삭제     | POST         | /userAuth/{id}/delete  |
| 유저 인증 승인     | POST         | /userAuth/{id}/approve |
| 유저 인증 거절     | POST         | /userAuth/{id}/deny    |
| 공지사항 작성 폼    | GET          | /notice/new            |
| 공지사항 작성      | POST         | /notice/save           |
| 공지사항 이미지 업로드 | POST         | /notice/upload         |
| 공지사항 수정      | PUT          | /notice/{noticeId}     |
| 공지사항 삭제      | DELETE       | /notice/{noticeId}     |

- 부트캠프

| **기능**      | **http 메서드** | **URI**                         |
|-------------|--------------|---------------------------------|
| 모든 부트캠프 보기  | GET          | /bootcamps                      |
| 부트캠프의 코스 보기 | GET          | /bootcamps/{bootcampId}/courses |
| 부트캠프 등록 폼   | GET          | /bootcamps/create               |
| 부트캠프 등록     | POST         | /bootcamps/create               |

- 코스

| **기능**      | **http 메서드** | **URI**          |
|-------------|--------------|------------------|
| 모집 중인 캠프 조회 | GET          | /bootcamps/camps |
| 코스 상세 보기    | GET          | /course/{id}     |

- 리뷰

| **기능**    | **http 메서드** | **URI**                    |
|-----------|--------------|----------------------------|
| 모든 리뷰 보기  | GET          | /reviews                   |
| 리뷰 검색하기   | GET          | /reviews/search            |
| 리뷰 정렬하기   | GET          | /reviews/sort              |
| 리뷰 상세 보기  | GET          | /reviews/{reviewId}        |
| 리뷰 작성하기 폼 | GET          | /reviews/new/{courseId}    |
| 리뷰 작성하기   | POST         | /reviews/new/{courseId}    |
| 리뷰 수정하기 폼 | GET          | /reviews/{reviewId}/edit   |
| 리뷰 수정하기   | POST         | /reviews/{reviewId}/edit   |
| 리뷰 삭제하기   | POST         | /reviews/{reviewId}/delete |

- 찜하기

| **기능** | **http 메서드** | **URI**                  |
|--------|--------------|--------------------------|
| 코스 찜하기 | GET          | /likes/course            |
| 리뷰 찜하기 | GET          | /likes/review/{reviewId} |

- 공지사항

| **기능**     | **http 메서드** | **URI**            |
|------------|--------------|--------------------|
| 공지사항 모두 보기 | GET          | /notice            |
| 공지사항 상세 보기 | GET          | /notice/{noticeId} |