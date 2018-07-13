
## 상대방과 주고받은 쪽지함 조회

| 메소드 | 경로     | 짧은 설명           |
| ------ | -------- | ------------------- |
| GET    | /message/{상대방 user_idx} | 상대방과 주고받은 쪽지 리스트 조회 |

### 요청 헤더

```
Content-Type : application/json
Authorization : 토큰값
```

### 응답 바디

#### 상대방과 주고받은 쪽지함 목록

```json
{
    "message": "get message success",
    "result": [
        {
            "to_user_name": "대추님",
            "from_user_name": "나",
            "contents": "저는 명짱이에용",
            "create_at": "2018-07-12T15:37:18.489Z",
            "time": "1시간 전"
        },
        {
            "to_user_name": "대추님",
            "from_user_name": "나",
            "contents": "안녕하세요.대추씨",
            "create_at": "2018-07-12T15:35:34.765Z",
            "time": "3시간 전"
        },
        {
            "to_user_name": "나",
            "from_user_name": "대추님",
            "contents": "안녕하세요, 저는 대추 언니 지현입니다",
            "create_at": "2018-07-12T15:32:55.876Z",
            "time": "3시간 전"
        }
    ]
}
```

#### 토큰 검증 실패

```json
{
    "message": "access denied"
}
```

