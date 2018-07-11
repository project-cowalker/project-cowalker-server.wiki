
## 마이페이지 수정하기

| 메소드 | 경로    | 짧은 설명                |
| ------ | ------- | ------------------------ |
| PUT    | /mypage | 나의 마이페이지 수정하기 |

### 요청 헤더

```
Content-Type : application/json
Authorization : 토큰값
```

### [ 요청 값 ]

### 요청 바디

- profile_img,background_img는 사진파일 업로드
- '모든 값'을 모두 보내야 함
- 수정하지 않은 값은 '기존 값'으로 보내야 함

```json
{
    "profile_img": "사진 업로드(없어도 됨)",
    "background_img": "사진 업로드(없어도 됨)",
    "position": "서울",
    "introduce": "안녕하세요, 규희입니다",
    "portfolio_url": "Limkyuhee",
    "aim": "공모전참여",
    "department": "콘텐츠",
    "area": "서울"
}
```

### 응답 바디

#### 수정 성공

```json
{
    "message": 'update success'
}
```

#### 수정 실패

```json
{
    "message": "access denied"
}
```
