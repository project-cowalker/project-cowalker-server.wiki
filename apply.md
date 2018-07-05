# 지원서

## 지원서 작성

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| POST   | /apply | 지원서 작성  |

### 요청 헤더

```
Content-Type: application/json
authorization : 로그인 토큰 값
```

### 요청 바디

* 안드로이드,웹은 portfolio_url에 파일 첨부, ios는 포트폴리오 링크

```json
{
	"introduce" : "소개",
	"portfolio_url" : "포트폴리오 주소 혹은 포트폴리오 업로드",
	"recruit_idx" : "모집 공고 id",
	"answers" : [
		{ "answer" : "1번째 질문의 대답"},
		{ "answer" : "2번째 질문의 대답" }
	]
}
```

### 요청 바디 예시

* 안드로이드,웹은 portfolio_url에 파일 첨부, ios는 포트폴리오 링크

```json
{
	"introduce" : "안녕하세요.저는 문지현입니다.",
	"portfolio_url" : "https://project-cowalker.s3.ap-northeast-2.amazonaws.com/1530643487481.txt",
	"recruit_idx" : "11",
	"answers" : [
		{ "answer" : "잘 할 수 있습니다." },
		{ "answer" : "뽑아주세요." }
	]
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

## 지원서 리스트 조회

| 메소드 | 경로   | 짧은 설명                                   |
| ------ | ------ | ------------------------------------------- |
| GET    | /apply | 로그인한 사용자가 지원한 참여하기 전체 조회 |

### 요청 헤더

```
Content-Type: application/json
authorization : 로그인 토큰 값
```

#### 조회 성공

```json
[
    {
        "apply_idx": "5b3d2b1de440364e0ec136a9",
        "introduce": "안녕하세요.저는 문지현입니다.",
        "portfolio_url": "https://project-cowalker.s3.ap-northeast-2.amazonaws.com/1530643487481.txt",
        "recruit_idx": "11",
        "applicant_idx": "45",
        "recruit_at": "2018-07-04T20:16:29.877Z",
        "answers": [
            {
                "answer": "잘 할 수 있습니다.",
                "question_idx": "1"
            },
            {
                "answer": "뽑아주세요.",
                "question_idx": "2"
            }
        ]
    },
    {
        "apply_idx": "5b3d2b4be440364e0ec136ac",
        "introduce": "안녕하세요.저는 봉구봉구입니다.",
        "portfolio_url": "https://project-cowalker.s3.ap-northeast-2.amazonaws.com/1530643487481.txt",
        "recruit_idx": "11",
        "applicant_idx": "45",
        "recruit_at": "2018-07-04T20:17:15.360Z",
        "answers": [
            {
                "answer": "잘 할 수 있습니다.",
                "question_idx": "1"
            },
            {
                "answer": "뽑아주세요.",
                "question_idx": "2"
            }
        ]
    }
]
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

## 내 지원서 조회

| 메소드 | 경로              | 짧은 설명                                   |
| ------ | ----------------- | ------------------------------------------- |
| GET    | /apply/:apply_idx | 로그인한 사용자가 지원한 참여하기 세부 조회 |

### 요청 헤더

```
Content-Type: application/json
authorization : 로그인 토큰 값
```

#### 조회 성공

```json
    {
        "apply_idx": "5b3d2b1de440364e0ec136a9",
        "introduce": "안녕하세요.저는 문지현입니다.",
        "portfolio_url": "https://project-cowalker.s3.ap-northeast-2.amazonaws.com/1530643487481.txt",
        "recruit_idx": "11",
        "applicant_idx": "45",
        "recruit_at": "2018-07-04T20:16:29.877Z",
        "answers": [
            {
                "answer": "잘 할 수 있습니다.",
                "question_idx": "1"
            },
            {
                "answer": "뽑아주세요.",
                "question_idx": "2"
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