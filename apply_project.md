## 내가 지원(or 참여)한 프로젝트 조회

| 메소드 | 경로   | 짧은 설명                             |
| ------ | ------ | ------------------------------------- |
| GET    | /apply | 지원한 프로젝트, 참여한 프로젝트 조회 |

### 요청 헤더

```
Content-Type: application/json
authorization : 로그인 토큰 값
```

#### 조회 성공

```json
[
    {
        "_id": {
            "project_idx": "5b3dec370779354ffc9fc5a5",
            "join": 0
        }
    },
    {
        "_id": {
            "project_idx": "5b3f3f28a989031a3ef84e3c",
            "join": 0
        }
    }
]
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