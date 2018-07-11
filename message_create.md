## 쪽지 보내기

| 메소드 | 경로                   | 짧은 설명   |
| ------ | ---------------------- | ----------- |
| POST   | /message/{상대방 id값} | 쪽지 보내기 |

### 요청 헤더

```
Content-Type : application/json
Authorization : 토큰값
```

### 요청 바디

```json
{
    "contents" : "쪽지 내용"
}
```

### 응답 바디

#### 쪽지 보내기 성공

```json
{
    "message": "send message success"
}
```

#### 쪽지 보내기 실패

```json
{
    "message": "ID does not exist"
}
```

#### 토큰 검증 실패

```json
{
    "message": "access denied"
}
```
