## 모집하기 

메소드 | 경로 | 짧은 설명
--- | --- | ---
POST | /project/recruit | 팀원 모집 

### 요청 헤더
~~~
Content-Type : application/json
authorization : token
~~~
### 요청 바디
```json
{
    "project_idx" : "프로젝트 고유 id",
    "position" : "PM",
    "start_date" : "2018-07-03",
    "end_date" : "2018-07-20",
    "number" : 3,
    "task": "활동",
    "activitiy" : "활동 시간 및 기간",
    "reward" : "혜택 및 보상",
    "area" : "활동 위치(상세주소)",
    "ability" : "필요 역량과 기술",
    "career":"요구 경력 및 경험",
    "preference":"우대사항",
    "comment" : "코멘트",
    "question_list" : ["질문1","질문2","질문3"] 
}
```
```json
* start_date, end_date : String (-넣어서 보내주세요)
```

### 응답 바디

#### 모집 실패
```json
{
    "message": "database failure"
}
```
#### 모집 성공
```json
{
    "message": "success"
}
```

***