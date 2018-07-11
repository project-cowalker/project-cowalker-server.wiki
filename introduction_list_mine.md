## 내 소개 페이지 조회(내가 접근시)

메소드 | 경로    | 짧은 설명
--- | ----- | ---------
GET | /intro | 내 소개 페이지 조회 

### 요청 헤더

```
Content-Type : application/json
Authorization : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoyLCJpYXQiOjE1MzEwOTk2NDcsImV4cCI6MTUzMzY5MTY0N30.oElkCl0nyKBIUBKP9ZsZjCETymmHiVCp7h90cX2syM0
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

#### 내 소개 페이지 조회 실패

```json
{
    "message": "get myIntro fail"
}
```


