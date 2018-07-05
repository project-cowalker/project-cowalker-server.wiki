# 모집

## 팀원 모집

| 메소드 | 경로     | 짧은 설명 |
| ------ | -------- | --------- |
| POST   | /recruit | 팀원 모집 |

### 요청 헤더

```
Content-Type: application/json
authorization : 로그인 토큰 값
```

### 요청 바디

```json
{
    "position" : "직책",
    "start_date" : "시작 날짜",
    "end_date" : "종료 날짜",
    "number" : "팀원수",
    "task": "활동",
    "activitiy" : "활동 시간 및 기간",
    "reward" : "혜택 및 보상",
    "area" : "활동 위치(상세주소)",
    "ability" : "필요 역량과 기술",
    "career":"요구 경력 및 경험",
    "preference":"우대사항",
    "comment" : "코멘트",
    "question" : ["질문1", "질문2", "질문3" , .. 배열]
}
```

### 요청 바디 예시

```json
{
    "position" : "PM",
    "start_date" : "2018-05-07",
    "end_date" : "2018-05-08",
    "number" : 4,
    "task": "활동",
    "activitiy" : "활동 시간 및 기간",
    "reward" : "혜택 및 보상",
    "area" : "활동 위치(상세주소)",
    "ability" : "필요 역량과 기술",
    "career":"요구 경력 및 경험",
    "preference":"우대사항",
    "comment" : "코멘트",
    "question" : ["질문1", "질문2", "질문3" , ..]
}
```

```json
start_date, end_date : String (-넣어서 보내주세요)
```

### 응답 바디

#### token 없을 때
```json
{
    "message" : "access denied"
}
```


#### 모집 실패

```json
{
    "message": "fail"
}
```

#### 모집 성공

```json
{
    "message": "success"
}
```