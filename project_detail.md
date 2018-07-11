
## 프로젝트 세부사항 읽어오기

| 메소드 | 경로                    | 짧은 설명              |
| ------ | ----------------------- | ---------------------- |
| GET    | /project/{프로젝트_idx} | 프로젝트 세부사항 조회 |

### 요청 헤더

```
Authorization : (토큰값이 있으면 로그인 한 상태, 없으면 안한 상태 둘다 가능!!) 
```

### 요청

```json
/project/5b3dd2387172d402215033d2
```

#### 조회 성공

### 응답 바디

#### 세부사항 가져오기 성공

```json
{
    "message": "success",
    "result": [
        {
            "uesr_idx" : "사용자 고유 id",
            "title": "다같이 놀자",
            "summary": "놀자",
            "area": "서울",
            "department": "블록체인",
            "aim": "목적",
            "explain": "누가 더 잘노나",
            "create_at": "2018-07-07T17:12:41.996Z",
            "img_url": [
                "https://project-cowalker.s3.ap-northeast-2.amazonaws.com/1530983561891.png"
            ],
            "project_user_name": "1",
            "project_user_profile_url": null
        }
    ],
    "user": "개설자"
}
```

```
* user  -> 총 4가지의 value값을 가진다. 

 - user : "개발자 " 
 - user : "참여하기"
 - user : "참여대기"
 - user : "참여완료"
```

#### 해당 프로젝트가 존재하지 않을 때

```json
{
    "message": "get project fail"
}
```

#### 로그인 안했을 때

```json
{
    "message": "success",
    "result": [
        {
            "title": "가영이와 소연이가 함께하는 웹개발",
            "summary": "웹개발 함께해요~~!!",
            "area": "서울",
            "department": "컨텐츠",
            "aim": "창업",
            "explain": "가영이와 소연이와 함께해요~~!",
            "create_at": "2018-07-07T09:07:30.197Z",
            "img_url": [
                "https://project-cowalker.s3.ap-northeast-2.amazonaws.com/1530954447799.jpg"
            ],
            "project_user_name": "김가영",
            "project_user_profile_url": null
        }
    ],
    "user": "참여하기"
}
```

