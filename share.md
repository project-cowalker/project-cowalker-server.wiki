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

- 프로젝트를 추천(or 공유)하는 경우 recruit_idx는 빈 문자열("") 보내기
```json
{
    "project_idx" : "프로젝트 id",
    "recruit_idx" : "모집 공고 id"
}
```

### 요청 바디 예시

```json
{
    "project_idx" : "5b4124fe7042192fed3d1ce3",
    "recruit_idx" : "5b41b0367042192fed3d1ce7"
}
```

### 응답 바디

#### 생성 성공

```json
{
    "message": "success",
    "sharer_idx" : "34"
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

