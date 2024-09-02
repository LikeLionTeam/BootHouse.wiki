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