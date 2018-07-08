## 모집 리스트 조회

| 메소드 | 경로                           | 짧은 설명                         |
| ------ | ------------------------------ | --------------------------------- |
| GET    | /project/{project_idx}/recruit | 모집 공고 전체 조회 (리스트 조회) |

### 요청

```json
/project/5b3dd2387172d402215033d2/recruit
```

#### 조회 성공

```json
{
    "message": "success",
    "result": [
        {
            "recruit_idx": "5b3ec989ca5c3444e4f802ed",
            "position": "IOS",
            "number": 5,
            "task": "ios개발 ",
            "dday": -8
        },
        {
            "recruit_idx": "5b3ecbf6ca5c3444e4f802ef",
            "position": "디자인 ",
            "number": 5,
            "task": "디자인 개발 ",
            "dday": -8
        },
        {
            "recruit_idx": "5b3ecc11ca5c3444e4f802f1",
            "position": "서버 ",
            "number": 5,
            "task": "서버 개발 ",
            "dday": -8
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

#### 

***