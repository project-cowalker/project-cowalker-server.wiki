
## 지원 멤버 조회

| 메소드 | 경로   | 짧은 설명                             |
| ------ | ------ | ------------------------------------- |
| GET    | /apply/:recruit_idx | 지원 멤버 조회 |

### 요청 헤더

```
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
            "applicant_idx": "75",
            "profile_url": "https://project-cowalker.s3.ap-northeast-2.amazonaws.com/1530870688166.png",
            "user_name": "바뀌었당",
            "position": "바뀌었당",
            "apply_idx" : "123123123",
            "recommend_idx": null
        },
        {
            "applicant_idx": "45",
            "profile_url": null,
            "user_name": "문대추",
            "position": null,
            "apply_idx" : "123123123",
            "recommend_idx": null
        },        
        {
            "applicant_idx": "3",
            "profile_url": null,
            "user_name": "김가영",
            "position": null,
            "apply_idx" : "123123123",
            "recommend_idx": null
        }
    ]
}
```
#### 조회 성공(리스트 없을 때)
```json
{
    "message": "no list"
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