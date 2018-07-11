
## 로그인

| 메소드 | 경로    | 짧은 설명 |
| ------ | ------- | --------- |
| POST   | /signin | 로그인    |

### 요청 헤더
~~~
Content-Type: application/json
~~~
### 요청 바디 (ios, WEB)
```json
{
	"email" : "bghgu@naver.com",
	"password" : "1234"
}
```
### 요청 바디 (android)

```json
{
	"email" : "bghgu@naver.com",
	"password" : "1234",
        "fcm_token" : "fcm토큰값"
}
```
### 응답 바디
##### token이 있을 경우 header의 Authorization에 넣어서 통신해야 한다
```json
{
    "message": "login success",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjozLCJpYXQiOjE0OTg3MTMxMjIsImV4cCI6MTUwMTMwNTEyMn0.bahoerjlnT8dJXVaqlsGhIgx6hDalLqkuBJee4a2Pto"
}
```
#### 잘못된 비밀번호
```json
{
    "message": "wrong password"
}
```
#### 잘못된 이메일
```json
{
    "message": "wrong email"
}
```