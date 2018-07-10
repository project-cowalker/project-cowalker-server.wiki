## 내가 지원한 프로젝트 조회

| 메소드 | 경로   | 짧은 설명                             |
| ------ | ------ | ------------------------------------- |
| GET    | /apply/apply_project | 지원한 프로젝트 조회 |

### 요청 헤더

```
Content-Type: application/json
authorization : 로그인 토큰 값
```

#### 조회 성공

```json
{
    "message": "success",
    "result": [
        {
            "img_url": [
                "https://project-cowalker.s3.ap-northeast-2.amazonaws.com/1530871591745.jpg"
            ],
            "_id": "5b3f3f28a989031a3ef84e3c",
            "title": "dd",
            "summary": "dd",
            "area": "강원도",
            "department": "컨텐츠",
            "aim": "사이드 프로젝트",
            "explain": "ss",
            "user_idx": 3,
            "create_at": "2018-07-06T10:06:32.218Z"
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

## 내가 참여한 프로젝트 조회

| 메소드 | 경로   | 짧은 설명                             |
| ------ | ------ | ------------------------------------- |
| GET    | /apply/enter_project| 참여한 프로젝트 조회 |

### 요청 헤더

```
Content-Type: application/json
authorization : 로그인 토큰 값
```

#### 조회 성공

```json
{
    "message": "success",
    "result": [
        {
            "img_url": [
                "https://project-cowalker.s3.ap-northeast-2.amazonaws.com/1530871591745.jpg"
            ],
            "_id": "5b3f3f28a989031a3ef84e3c",
            "title": "dd",
            "summary": "dd",
            "area": "강원도",
            "department": "컨텐츠",
            "aim": "사이드 프로젝트",
            "explain": "ss",
            "user_idx": 3,
            "create_at": "2018-07-06T10:06:32.218Z"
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
## 남이 참여한 프로젝트 조회

| 메소드 | 경로   | 짧은 설명                             |
| ------ | ------ | ------------------------------------- |
| GET    | /apply/enter_project/{user_idx}| 참여한 프로젝트 조회 |

### 요청 헤더

```
Content-Type: application/json
authorization : 로그인 토큰 값(상관없음)
```

#### 조회 성공

```json
{
    "message": "success",
    "result": [
        {
            "img_url": [
                "https://project-cowalker.s3.ap-northeast-2.amazonaws.com/1530871591745.jpg"
            ],
            "_id": "5b3f3f28a989031a3ef84e3c",
            "title": "dd",
            "summary": "dd",
            "area": "강원도",
            "department": "컨텐츠",
            "aim": "사이드 프로젝트",
            "explain": "ss",
            "user_idx": 3,
            "create_at": "2018-07-06T10:06:32.218Z"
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