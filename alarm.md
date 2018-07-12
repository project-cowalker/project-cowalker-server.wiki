# 알람

## 내 알람 메시지 조회

메소드 | 경로    | 짧은 설명
--- | ----- | ---------
GET | /alarm | 내 알람 메시지 조회 

### 요청 헤더

```
Content-Type : application/json
Authorization : 토큰값
```

### 응답 바디

#### 알람 메시지 조회 성공

```json
{
    "message": "get alarm success",
    "result": [
        {
            "project_name": "개설입니다~~!",
            "contents": "축하합니다! 개설입니다~~!의 참여 멤버가 되셨습니다.",
            "create_at": "2018-07-12T11:16:39.717Z",
            "time": "7분 전"
        }
    ]
}
```
#### 알람 리스트가 없을 때
```json
{
    "message": "no alarm list"
}
```