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