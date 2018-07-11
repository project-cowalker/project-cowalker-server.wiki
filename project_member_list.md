
## 프로젝트 참여멤버 조회하기

| 메소드 | 경로                         | 짧은 설명                                 |
| ------ | ---------------------------- | ----------------------------------------- |
| GET    | /project/team/{프로젝트_idx} | 프로젝트에 현재 참여하고 있는 멤버들 조회 |

### 요청 헤더

```

```

### 요청

```json
/project/team/5b4214e17042192fed3d1d0c
```

#### 조회 성공

### 응답 바디

#### 세부사항 가져오기 성공

```json
{
    "message": "success",
    "member": [
        {
            "member_idx": 2,
            "position": "PM",
            "profile_url": "https://s3.ap-northeast-2.amazonaws.com/project-cowalker/20150325011725_607965_500_508.jpg"
        },
        {
            "member_idx": 3,
            "position": "서버",
            "profile_url": null
        }
    ]
}
```

#### 해당 프로젝트가 존재하지 않을 때

```json
{
    "message": "get project fail"
}
```



