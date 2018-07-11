
## 추천서 가져오기

| 메소드 | 경로       | 짧은 설명                                          |
| ------ | ---------- | -------------------------------------------------- |
| GET    | /recommend | 추천링크를 통해 지원서를 작성한 경우 추천서 보여주기 |

### 요청 헤더

```
Content-Type: application/json
authorization : 로그인 토큰 값
```

### 요청 쿼리

```
recommend_idx : "추천 고유 idx"
```

### 응답 바디

#### 조회 성공

```json
{
    "message": "success",
    "result": [
        {
            "recommend_idx": 8,
            "recommender_idx": 45,
            "reason": "귀여우니까",
            "project_idx": null,
            "recruit_idx": "5b3fbf86ec2db7763198a254"
        }
    ]
}
```

#### 조회 실패

```json
{
    "message": "database failure"
}
```

#### token 없을 때

```json
{
    "message": "access denied"
}
```



