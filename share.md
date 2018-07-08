# 공유

| 메소드 | 경로   | 짧은 설명                      |
| ------ | ------ | ------------------------------ |
| POST   | /share | 공유하는 사람에 대한 정보 생성 |

### 요청 헤더

```
Content-Type: application/json
authorization : 로그인 토큰 값
```

### 요청 바디

* 1) **모집 공고**를 공유하는 경우에는 recruit_idx만, 
* 2) **프로젝트**를 공유하는 경우에는 project_idx만 전달

```json
{
    "recruit_idx" : "모집 공고 id",
    "project_idx" : "프로젝트 id"
}
```

### 요청 바디 예시

```json
{
    "project_idx" : "5b3f3f28a989031a3ef84e3c",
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

