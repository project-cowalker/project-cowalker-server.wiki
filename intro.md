# 내 소개
## 내 소개 페이지 조회(일반 사용자 접근시)

메소드 | 경로    | 짧은 설명
--- | ----- | ---------
GET | /intro/{user_idx} | 내 소개 페이지 조회 

### 요청 헤더

```
Content-Type : application/json
```

### 응답 바디

#### 내 소개 페이지 조회 성공

```json
{
    "message": "success",
    "result": [
        {
            "intro_idx": "5b42bac4d3f1380bd409e007",
            "intro_contents": "자기소개.....",
            "intro_img_url": [
                "https://project-cowalker.s3.ap-northeast-2.amazonaws.com/1531101471902.md"
            ]
        }
    ]
}
```

## 내 소개 페이지 조회(내가 접근시)

메소드 | 경로    | 짧은 설명
--- | ----- | ---------
GET | /intro | 내 소개 페이지 조회 

### 요청 헤더

```
Content-Type : application/json
Authorization : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoyLCJpYXQiOjE1MzEwOTk2NDcsImV4cCI6MTUzMzY5MTY0N30.oElkCl0nyKBIUBKP9ZsZjCETymmHiVCp7h90cX2syM0
```

### 응답 바디

#### 내 소개 페이지 조회 성공

```json
{
    "message": "success",
    "result": [
        {
            "intro_idx": "5b42bac4d3f1380bd409e007",
            "intro_contents": "자기소개.....",
            "intro_img_url": [
                "https://project-cowalker.s3.ap-northeast-2.amazonaws.com/1531101471902.md"
            ]
        }
    ]
}
```

#### 내 소개 페이지 조회 실패

```json
{
    "message": "get myIntro fail"
}
```

## 내 소개 페이지 작성

메소드  | 경로   | 짧은 설명
---- | ---- | --------------
POST | /intro | 내 소개 페이지 작성 

### 요청 헤더

```
Content-Type : application/json
Authorization : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoyLCJpYXQiOjE1MzEwOTk2NDcsImV4cCI6MTUzMzY5MTY0N30.oElkCl0nyKBIUBKP9ZsZjCETymmHiVCp7h90cX2syM0
```

### 요청 바디

```json
{
    "contents" : "안녕하세요... 자기소개 문구....",
    "img" : ["이미지", "이미지"]
}
```

### 응답 바디

#### 자기소개 저장 성공

```json
{
    "message": "save myIntro success"
}
```

#### 자기소개 저장 실패

```json
{
    "message": "save myIntro fail"
}
```

#### 토큰 검증 실패

```json
{
    "message": "access denied"
}
```

## 내 소개 페이지 수정

메소드  | 경로      | 짧은 설명
---- | ------- | ---------
PUT | /intro/{intro_idx} | 내 소개 페이지 수정 

### 요청 헤더

```
Content-Type : application/json
```

### 요청 바디

```json
{
    "contents" : "안녕하세요... 자기소개 문구....",
    "img" : ["이미지", "이미지"]
}
```

### 응답 바디

#### 자기소개 수정 성공

```json
{
    "message": "update myIntro success"
}
```

#### 자기소개 수정 실패

```json
{
    "message": "update myIntro fail"
}
```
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

