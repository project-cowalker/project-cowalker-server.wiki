## 팀원 모집하기 삭제 - 개설자

| 메소드 | 경로                                         | 짧은 설명      |
| ------ | -------------------------------------------- | -------------- |
| DELETE | /project/{project_idx}/recruit/{recruit_idx} | 모집 공고 삭제 |

### 요청 헤더

```
authorization : token
```

### 요청

```json
/project/5b3dd2387172d402215033d2/recruit/5b3ecc11ca5c3444e4f802f1
```

### 응답 바디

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

#### 조회 실패( DB에 없는 project_idx, recruit_idx를 줄 경우)

```json
{
    "message": "Bad Request"
}