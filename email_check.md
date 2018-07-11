
## 이메일 중복체크

| 메소드 | 경로                                  | 짧은 설명       |
| ------ | ------------------------------------- | --------------- |
| GET    | /signup/check?email=lkh2118@naver.com | 이메일 중복체크 |

### 요청 헤더

    Content-Type : application/json

### 응답 바디

#### 이메일 중복체크 실패(아이디가 이미 있을 경우)

    {
        "message": "Already Exists"
    }

#### 이메일 중복체크 성공

    {
        "message": "success"
    }
