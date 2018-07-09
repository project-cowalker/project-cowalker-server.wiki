## 지원서 조회(개설자)

| 메소드 | 경로                             | 짧은 설명                    |
| ------ | -------------------------------- | ---------------------------- |
| GET    | /apply/:apply_idx/:applicant_idx | 참여자의 지원서 조회(개설자) |

### 요청 헤더

```
Content-Type: application/json
authorization : 로그인 토큰 값
```

### 요청 파라미터

```
apply_idx : 지원 고유 idx
applicant_idx : 지원자 idx 
join : 참여 여부 (수락 : 1, 거절 : 2 | default : 0)
```

#### 조회 성공


```json
{
    "message": "success",
    "result": [
        {
            "apply_idx": "5b41e485d1ed8e0f8c42071a",
            "introduce": "안녕하세요.저는 봉구봉구입니다.",
            "portfolio_url": "https://project-cowalker.s3.ap-northeast-2.amazonaws.com/1530643487481.txt",
            "phone": "010-4079-4493",
            "recruit_idx": "5b3ded48513a465fc039e68b",
            "applicant_idx": "45",
            "recruit_at": "2018-07-08T10:16:37.062Z",
            "answers": [
                "잘 할 수 있습니다.",
                "뽑아주세요."
            ]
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

#### 권한이 없을 때

```json
{
    "message": "fail (no rights)"
}
```
