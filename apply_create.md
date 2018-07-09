# 지원서

## 지원서 작성

| 메소드 | 경로   | 짧은 설명   |
| ------ | ------ | ----------- |
| POST   | /apply | 지원서 작성 |

### 요청 헤더

```
Content-Type: application/json
authorization : 로그인 토큰 값
```

### 요청 쿼리 (추천 or 공유하는 경우만) 

```
recommend_idx : 추천 고유 idx
project_idx : 프로젝트 고유 idx (프로젝트를 추천하는 경우)
recruit_idx : 모집 고유 idx (모집 공고를 추천하는 경우)
```

### 요청 바디

```json
{
    "introduce" : "소개",
    "portfolio_url" : "포트폴리오 주소",
    "phone" : "연락처",
    "recruit_idx" : "모집 공고 id",
    "project_idx" : "프로젝트 id",
    "position" : "모집 역할",
    "answers" : ["1번째 질문의 대답", "2번째 질문의 대답"]
}
```

### 요청 바디 예시

```json
{
    "introduce" : "안녕하세요.저는 문지현입니다.",
    "portfolio_url" : "https://project-cowalker.s3.ap-northeast-2.amazonaws.com/1530643487481.txt",
    "phone" : "010-1234-5678",
    "recruit_idx" : "11",
    "project_idx" : "5b3f3f28a989031a3ef84e3c",
    "position" : "PM",
    "answers" : ["잘 할 수 있습니다.", "뽑아주세요."]
}
```

### 응답 바디

#### 생성 성공

```json
{
    "message": "success"
}
```

#### 생성 실패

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





## 지원서 작성 - 추천 및 공유하기

| 메소드 | 경로   | 짧은 설명   |
| ------ | ------ | ----------- |
| POST   | /apply | 지원서 작성  |

### 요청 헤더

```
Content-Type: application/json
authorization : 로그인 토큰 값
```

### 요청 쿼리

|**1. 추천**                                                   |
| ------------------------------------------------------------ |
| recommend_idx : 추천 idx<br />project_idx : 프로젝트 고유 idx (프로젝트를 추천하는 경우)<br />recruit_idx : 모집 고유 idx (모집 공고를 추천하는 경우) |
|**2. 공유**                                                 |
| sharer_idx : 공유하는 사람 idx<br />project_idx : 프로젝트 고유 idx (프로젝트를 추천하는 경우)<br />recruit_idx : 모집 고유 idx (모집 공고를 추천하는 경우) |

### 요청 바디

```json
{
    "introduce" : "소개",
    "portfolio_url" : "포트폴리오 주소",
    "phone" : "연락처",
    "recruit_idx" : "모집 공고 id",
    "project_idx" : "프로젝트 id",
    "position" : "모집 역할",
    "answers" : ["1번째 질문의 대답", "2번째 질문의 대답"]
}
```

### 요청 바디 예시

```json
{
    "introduce" : "안녕하세요.저는 문지현입니다.",
    "portfolio_url" : "https://project-cowalker.s3.ap-northeast-2.amazonaws.com/1530643487481.txt",
    "phone" : "010-1234-5678",
    "recruit_idx" : "11",
    "project_idx" : "5b3f3f28a989031a3ef84e3c",
    "position" : "PM",
    "answers" : ["잘 할 수 있습니다.", "뽑아주세요."]
}
```

### 응답 바디

#### 생성 성공

```json
{
    "message": "success"
}
```

#### 생성 실패

```json
{
    "message": "database failure"
}
```
#### 추천한 사람과 추천받은 사람이 같을 때
```json
{
    "message": "recommender and recommendee are same"
}
```
#### token 없을 때

```json
{
    "message": "access denied"
}
```



