## 나의 마이페이지 보기

| 메소드 | 경로    | 짧은 설명            |
| ------ | ------- | -------------------- |
| GET    | /mypage | 나의 마이페이지 보기 |

### 요청 헤더

```
Authorization : 토큰값
```

### 응답 바디

#### 나의 마이페이지 보기 성공

```json
{
    "message": "success",
    "data": [
        {
            "profile_url": "프로필 사진",
            "background_url": "배경사진",
            "name": "이름",
            "position": "직책",
            "point": "내 씨앗 포인트",
            "introduce": "자기소개",
            "portfolio_url": "이메일 혹은 포트폴리오 url 등 사용자가 등록하고 싶은 주소",
            "aim": "목적",
            "department": "분야",
            "area": "위치"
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

