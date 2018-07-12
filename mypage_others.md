## 타인의 마이페이지 보기

| 메소드 | 경로               | 짧은 설명                     |
| ------ | ------------------ | ----------------------------- |
| GET    | /mypage/{user_idx} | 해당 사용자의 마이페이지 보기 |

### 요청 헤더

```
Authorization : (토큰값이 있으면 로그인 한 상태, 없으면 안한 상태 둘다 가능!!)
```

### 응답 바디

#### * 응답바디 값 설명 *

```
* 마이페이지로 넘어갈 때, 마이페이지의 '수정하기'버튼 유/무를 판단하기 위한 값
"user_status": "다른 사람의 페이지" or "나의 페이지"
```

## 성공시

#### 1. user_idx가 자신이 아닐 때 (타인의 페이지 조회)

```json
{
     "message": "success",
    "data": [
        {
            "user_idx": "유저 idx값",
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
    ],
    "user_status": "타인의 페이지"
}
```

#### 2. user_idx가 자기자신일 때 (나의 페이지 조회)

```json
{
     "message": "success",
    "data": [
        {
            "user_idx": "유저 idx값",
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
    ],
    "user_status": "나의 페이지"
}
```

## 실패시

#### 해당 user_idx값이 없을 때

```json
{
    "message": "access denied"
}
```
