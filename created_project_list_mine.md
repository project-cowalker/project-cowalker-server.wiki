
## 내가 개설한 프로젝트들 읽어오기

| 메소드 | 경로          | 짧은 설명                            |
| ------ | ------------- | ------------------------------------ |
| GET    | /user/project | 내가 개설한 프로젝트 리스트 가져오기 |

### 요청 헤더

```
Authorization : 토큰값
```

#### [조회 성공]

### 응답 바디

#### 개설한 프로젝트 리스트 가져오기 성공

```json
{
    "message": "success",
    "result": [
        {
            "project_idx": "5b4755b9d2b973301fe964a7",
            "title": "다시다시",
            "summary": "1234testㅇㅇ",
            "area": "서울",
            "department": "안녕",
            "aim": "히히",
            "explain": "test",
            "create_at": "2018-07-07T08:33:12.604Z",
            "img_url": [
                "https://project-cowalker.s3.ap-northeast-2.amazonaws.com/1530952392068.png"
            ]
        },
        {
            "title": "다시다시2",
            "summary": "1234testㅇㅇ",
            "area": "서울",
            "department": "안녕",
            "aim": "히히",
            "explain": "test",
            "create_at": "2018-07-07T08:33:22.560Z",
            "img_url": [
                "https://project-cowalker.s3.ap-northeast-2.amazonaws.com/1530952402251.png"
            ]
        }
    ]
}
```

#### 성공 (내가 개설한 프로젝트가 없을 때)

```json
{
    "message": "success",
    "result": []
}
```

#### 토큰값이 유효하지 않을 때

```json
{
    "message": "access denied"
}
```
