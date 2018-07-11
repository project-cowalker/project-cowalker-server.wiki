## 내 자기소개 삭제

메소드  | 경로      | 짧은 설명
---- | ------- | ---------
DELETE | /intro/{intro_idx} | 내 자기소개 삭제 

### 요청 헤더

```
Content-Type : application/json
```

### 응답 바디

#### 내 자기소개 삭제 성공

```json
{
    "message": "delete success"
}
```

#### 내 자기소개 삭제 실패

```json
{
    "message": "Bad Request"
}
```

