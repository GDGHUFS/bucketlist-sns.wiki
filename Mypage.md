# Mypage
> user profile 확인 및 수정

## Profile 정보 받기
``` 
[req] GET /mypage
header : {
     authorization: token(string)
}
```

```
[res]
status code : 200
{
  "msg": "user profile",
  "info": {
    "email": "test@naver.com",
    "name": "test",
    "birth": "2021-02-10T15:00:00.000Z",
    "death": "2021-03-04T15:00:00.000Z",
    "profile_image": "http://localhost:3001/upload/2021-02-21/20210221114000_스크린샷(1).png",
    "profile_detail": "test",
    "following_tags": [
      "trip",
      "book"
    ]
  }
}
```

## Profile update
```
[req] PUT /mypage/update
header : {
     authorization: token(string)
}
body : {
     name : (string)
     birth : (date)
     death : (date)
     profile_image : (file) // 나중에 구현
     profile_detail : (string)
}
```

```
[res] 
status code : 200
{ 
     msg : 'profile update success'
}
```