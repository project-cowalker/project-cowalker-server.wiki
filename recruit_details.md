## 모집 세부사항 조회

| 메소드 | 경로                                         | 짧은 설명           |
| ------ | -------------------------------------------- | ------------------- |
| GET    | /project/{project_idx}/recruit/{recruit_idx} | 모집 공고 세부 조회 |

### 요청 헤더

```
authorization : token
```

### 요청

```json
/project/5b3dd2387172d402215033d2/recruit/5b3ecc11ca5c3444e4f802f1
```

#### 조회 성공

```json
{
    "message": "success",
    "result": [
        {
            "start_date": "2018-07-03T00:00:00.000Z",
            "end_date": "2018-07-20T00:00:00.000Z",
            "position": "서버",
            "number": 4,
            "task": "활동",
            "activity" : "활동 기간입니다",
            "reward" : "보상수정",
            "area" : "위치",
            "ability" : "필요역량",
            "career": "경력",
            "preference": "노원 주민 우대",
            "comment": "서버 잘하시는 분!! 찾아요!!"
        }
    ],
   "btnResult": "참여하기",
}
```

```json
* btnResult  -> 총 4가지의 value값을 가진다. 

 - btnResult : "개설자 " 
 - btnResult : "참여하기"
 - btnResult : "참여대기"
 - btnResult : "참여완료"
```

#### 조회 실패

```json
{
    "message": "database failure"
}
```

#### 