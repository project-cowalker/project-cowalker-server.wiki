## 팀원 모집하기 수정 - 개설자

| 메소드 | 경로                                         | 짧은 설명      |
| ------ | -------------------------------------------- | -------------- |
| PUT    | /project/{project_idx}/recruit/{recruit_idx} | 모집 공고 수정 |

### 요청 헤더

```
Content-Type : application/json
authorization : token
```

### 요청

```json
/project/5b3dd2387172d402215033d2/recruit/5b3ecc11ca5c3444e4f802f1
```

### 요청 바디

```json
{
    "position" : "PM",
    "start_date" : "2018-07-03",
    "end_date" : "2018-07-20",
    "number" : 3,
    "task": "활동(수정)",
    "activitiy" : "활동 시간 및 기간 (수정)",
    "reward" : "혜택 및 보상 (수정)",
    "area" : "활동 위치 (수정)",
    "ability" : "필요 역량과 기술 (수정)",
    "career":"요구 경력 및 경험 (수정)",
    "preference":"우대사항 (수정)",
    "comment" : "코멘트 (수정)",
    "question_list" : ["질문1", "질문2", "질문3"]
}
```

#### token 없을 때

```json
{
    "message": "access denied"
}
```

#### 조회 성공

```json
{
    "message" : "success"
}
```

#### 조회 실패

```json
{
    "message" : "database failure"
}
```