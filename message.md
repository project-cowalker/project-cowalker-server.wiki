# 쪽지
## 쪽지 보내기

메소드 | 경로    | 짧은 설명
--- | ----- | ---------
POST | /message/{from_idx} | 쪽지 보내기 

### 요청 헤더

```
Content-Type : application/json
Authorization : 토큰값
```

### 요청 바디

```json
{
    "contents" : "쪽지 내용"
}
```

### 응답 바디

#### 쪽지 보내기 성공

```json
{
    "message": "send message success"
}
```

#### 쪽지 보내기 실패

```json
{
    "message": "ID does not exist"
}
```

#### 토큰 검증 실패

```json
{
    "message": "access denied"
}
```

## 내 쪽지함 조회

메소드  | 경로   | 짧은 설명
---- | ---- | --------------
GET | /message | 내 쪽지 리스트 조회 

### 요청 헤더

```
Content-Type : application/json
Authorization : 토큰값
```

### 응답 바디

#### 내 쪽지함 목록

```json
{
    "message": "get message success",
    "result": [
        {
            "partner_idx": 4,
            "partner_name": "성누리",
            "partner_profile_url": "이미지 주소",
            "contents": "잘부탁드립니다",
            "create_at": "2018-07-06T02:30:07.623Z"
        },
        {
            "partner_idx": 3,
            "partner_name": "김가영",
            "partner_profile_url": "이미지 주소",
            "contents": "잘부탁드립니다",
            "create_at": "2018-07-06T01:29:02.718Z"
        }
    ]
}
```

#### 토큰 검증 실패

```json
{
    "message": "access denied"
}
```

## 상대방과 주고 받은 쪽지 조회

메소드  | 경로      | 짧은 설명
---- | ------- | ---------
GET | /message/{from_idx} | 상대방과 주고 받은 쪽지 조회 

### 요청 헤더

```
Content-Type : application/json
Authorization : 토큰값
```

### 응답 바디

#### 쪽지 내용

```json
{
    "message": "get message success",
    "result": [
        {
            "to_user_name": "김가영",
            "from_user_name": "나",
            "contents": "저기요",
            "create_at": "2018-07-06T01:26:07.586Z"
        },
        {
            "to_user_name": "나",
            "from_user_name": "김가영",
            "contents": "안녕하세요",
            "create_at": "2018-07-06T01:26:23.206Z"
        },
        {
            "to_user_name": "김가영",
            "from_user_name": "나",
            "contents": "반갑습니다",
            "create_at": "2018-07-06T01:26:31.481Z"
        },
        {
            "to_user_name": "나",
            "from_user_name": "김가영",
            "contents": "잘부탁드립니다",
            "create_at": "2018-07-06T01:29:02.718Z"
        }
    ]
}
```

#### 토큰 검증 실패

```json
{
    "message": "access denied"
}
```
## 상대방과 주고 받은 쪽지 삭제

메소드  | 경로      | 짧은 설명
---- | ------- | ---------
DELETE | /message/{from_idx} | 상대방과 주고 받은 쪽지 삭제 

### 요청 헤더

```
Content-Type : application/json
Authorization : 토큰값
```

### 응답 바디

#### 세부 컬렉션 삭제 성공

```json
{
    "message": "delete message success"
}
```

#### 세부 컬렉션 삭제 실패

```json
{
    "message": "delete message fail"
}
```

#### 토큰 검증 실패

```json
{
    "message": "access denied"
}
```

