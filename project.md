# 프로젝트 
## 프로젝트 생성

| 메소드 | 경로     | 짧은 설명     |
| ------ | -------- | ------------- |
| POST   | /project | 프로젝트 생성 |

### 요청 헤더

```
Content-Type: application/json
authorization : token
```

### 요청 바디

```json
{
    "title": "같이 블라블라",
    "summary": "저는 블라블라",
    "area" : "서울",
    "department" : "개발자",
    "aim" : "창업",
    "explain": "블라블라블라",
    "img_url" : [
        이미지, 이미지 ...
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
    "message": "fail"
}
```

#### token 없을 때

```json
{
    message: "access denied"
}
```