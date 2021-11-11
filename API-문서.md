### header

```json
{
  "header":  {
    "Authorization": "str"
  }
}
```
 // 임시로 특정문자열 'wheat'


# 0. 로그인 페이지

## Google Oauth 로그인

`/login/google`

### post

- parameters

```json
{
  "googleId": "str",
  "email": "str"
}
```

- response

```json
{
  "success": "bool",
  "message": "str"
}
```





# 1. 닉네임 설정 페이지

## 사용자 닉네임

`/users/nickname`

### post

- parameters 

```json
{
  "nickname": "str",
  "googleId": "str"
}
```

- response

```json
{
  "success": "bool",
  "message": str
}
```

### get

- parameters

```json
{
  "googleId": "str"
}
```

- response

```json
{
  "success": "bool",
  "data": {
    "nickname": "str"
  },
  "message": str
}
```



# 2. 메인 페이지

## 사용자 포스트

`/posts/:id`

### get

- parameters

```json
{
  "date": "yyyy-mm-dd",
}
```

- response

```json
{
  "success": "bool",
  "data": [
    {
      "createdAt": "str",
      "imageUrl": "str",
      "textContent": "str",
      "tagArr": "str"
    },
    {
      ...
    }
  ],
  "message": "str"
}
```

## 달력 표시

`/calendar/:id`

### get

- parameters

```json
{
  "year": "number",
  "month": "number"
}
```

- response

```json
{
  "success": "bool",
  "data": [
    1,2,3,4,5
  ],
  "message": "str"
}
```

## 팔로잉 목록 불러오기

`/following/main`

### get

- parameters

```json
{
  
}
```

- response

```json
{
  
}
```

## 포스트 타이틀 불러오기

`/`

### get

- parameters

```
{

}
```

- response

```
{

}
```

### post

- parameters

````
{

}
````

- response

```
{

}
```



# 3. 포스트 페이지

## 사진 업로드

### post

- parameters

```json
{
  
}
```

- response

```
{

}
```



## 포스트 업로드

### post

- parameters

```json
{
  
}
```

- response

```
{

}
```

