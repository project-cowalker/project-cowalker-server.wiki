
## 지원 멤버 조회

| 메소드 | 경로   | 짧은 설명                             |
| ------ | ------ | ------------------------------------- |
| GET    | /apply/:recruit_idx | 지원 멤버 조회 |

### 요청 헤더

```
Content-Type: application/json
authorization : 로그인 토큰 값
```
### 요청 파라미터

```
recruit_idx : 모집 공고 고유 idx
```

#### 조회 성공

```json
{
    "message": "success",
    "result": [
        {
            "applicant_idx": "75"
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

#### 권한 없을 때

```json
{
    "message": "fail (no rights)"
}
```

#### token 없을 때

```json
{
    "message": "access denied"
}
```