## 내 소개 페이지 조회(일반 사용자 접근시)

메소드 | 경로    | 짧은 설명
--- | ----- | ---------
GET | /intro/{user_idx} | 내 소개 페이지 조회 

### 요청 헤더

```
Content-Type : application/json
```

### 응답 바디

#### 내 소개 페이지 조회 성공

```json
{
    "message": "success",
    "result": [
        {
            "intro_idx": "5b42bac4d3f1380bd409e007",
            "intro_contents": "자기소개.....",
            "intro_img_url": [
                "https://project-cowalker.s3.ap-northeast-2.amazonaws.com/1531101471902.md"
            ]
        }
    ]
}
```

