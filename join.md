## 회원가입

| 메소드 | 경로    | 짧은 설명 |
| ------ | ------- | --------- |
| POST   | /signup | 회원가입  |

### 요청 헤더
~~~
Content-Type: application/json
~~~
### 요청 바디
```json
{
	"email" : "bghgu@naver.com",
	"password" : "1234",
	"name" : "배다슬"
}
```
### 응답 바디
#### 중복된 이메일
```json
{
    "message": "please check email"
}
```
#### 회원가입 성공
```json
{
    "message": "success"
}
```

