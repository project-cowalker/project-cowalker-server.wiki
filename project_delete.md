## 프로젝트 삭제

| 메소드 | 경로                    | 짧은 설명     |
| ------ | ----------------------- | ------------- |
| DELETE | /project/{프로젝트_idx} | 프로젝트 삭제 |

### 요청 헤더

```
Content-Type: application/json
```

### 요청 바디

```json

```

### 응답 바디

#### 삭제 성공

```json
{
    "message" : "delete success"
}
```

#### 삭제 실패(프로젝트_idx값이 존재하지 않을 때)

```json
{
    "error" : "Bad Request"
}
```



