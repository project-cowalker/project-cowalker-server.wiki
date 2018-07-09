
## 참여 수락, 거절(개설자)

| 메소드 | 경로                                  | 짧은 설명                                   |
| ------ | ------------------------------------- | ------------------------------------------- |
| PUT   | /apply/:apply_idx/:applicant_idx/join/:join | 참여 요청에 대한 개설자의 참여 수락 or 거절 |

### 요청 헤더

```
Content-Type: application/json
authorization : 로그인 토큰 값
```

### 요청 파라미터

```
apply_idx : 지원 고유 idx
applicant_idx : 지원자 idx 
join : 참여 여부 (수락 : 1, 거절 : 2 | default : 0)
```

#### 조회 성공


```json
{
    "message": "success"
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

#### 권한이 없을 때

```json
{
    "message": "fail (no rights)"
}
```
