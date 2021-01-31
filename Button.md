# Push Button
> 좋아요 버튼 누르기 / 취소하기

## Push like button or unlike button
```
[req] POST /like
header : {
        authorization: token (String)
}
{
        bucket_id: bucket_id (Int) // 좋아요 누른 버킷의 id
        button: 'like' or 'unlike' (String) // 좋아요 버튼 눌렀을 때 : 'like' or 좋아요 취소 : 'unlike'
}
```

```
[res]
status code : 200
{
        'msg': 'like bucket' or 'unlike bucket' (String)
}

status code : 400 
```