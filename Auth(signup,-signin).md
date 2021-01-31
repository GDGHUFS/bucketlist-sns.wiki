# Auth

## Signup
```
POST /signup
{
        email (String),
        password (String),
        name (String),
        birth (String),
        death (String),
        profile_image (Object),
        profile_detail (String),
        tag (String)
}
```

## Signin
```
POST /signin
{
        email (String),
        password (String)
}
```