
## 내 쪽지함 조회

| 메소드 | 경로     | 짧은 설명           |
| ------ | -------- | ------------------- |
| GET    | /message | 내 쪽지 리스트 조회 |

### 요청 헤더

```
Authorization : 토큰값
```

### 응답 바디

#### 내 쪽지함 목록

```json
{
    "message": "get message success",
    "result": [
        {
            "partner_idx": 4,
            "partner_name": "성누리",
            "partner_profile_url": "이미지 주소",
            "contents": "잘부탁드립니다",
            "create_at": "2018-07-06T02:30:07.623Z",
            "time": "1시간 전"
        },
        {
            "partner_idx": 3,
            "partner_name": "김가영",
            "partner_profile_url": "이미지 주소",
            "contents": "잘부탁드립니다",
            "create_at": "2018-07-06T01:29:02.718Z",
            "time": "1시간 전"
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

