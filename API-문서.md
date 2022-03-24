- header

```json
{
  "header":  {
    "Authorization": "str" // 임시로 특정문자열 'wheat'
  }
}
```

- googleId

토큰 구현 후에는 유저 식별은 헤더 토큰으로 진행하도록 수정해야 함

- [/login/google](https://github.com/42openproject/whatdidyoueat/wiki/API_login_google)
- [/users/nickname](https://github.com/42openproject/whatdidyoueat/wiki/API_users_nickname)
- [/users/nickname/check/:id](https://github.com/42openproject/whatdidyoueat/wiki/API_users_nickname_check_id)
- [/posts/:id](https://github.com/42openproject/whatdidyoueat/wiki/API_posts_id)
- [/calendar/:id](https://github.com/42openproject/whatdidyoueat/wiki/API_calendar_id)
- [/follow/main](https://github.com/42openproject/whatdidyoueat/wiki/API_follow_main)
- [/titles/:id](https://github.com/42openproject/whatdidyoueat/wiki/API_titles_id)
- [/explore](https://github.com/42openproject/whatdidyoueat/wiki/API_explore)
- [/follow/count/:id](https://github.com/42openproject/whatdidyoueat/wiki/API_follow_count_id)
- [/users/:id/tag](https://github.com/42openproject/whatdidyoueat/wiki/API_users_id_tag)
- [/users/:id/tag/:tagId](https://github.com/42openproject/whatdidyoueat/wiki/API_user_id_tag_tagid)
- [/users/:id/profileImg](https://github.com/42openproject/whatdidyoueat/wiki/API_user_id_profileImg)
# 0. 로그인 페이지

## Google Oauth 로그인

/login/google

### 🟢post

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
  "data": {
    "isSigned": "bool"
  }
  "message": "str"
}
```





# 1. 닉네임 설정 페이지

## 사용자 닉네임

/users/nickname

### 🟢post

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

### 🟢get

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

## 사용자 닉네임 중복 확인

/users/nickname/check/:id

### 🟢get

- parameters 

```json
{
}
```
- response

```json
{
  "success": "bool",
  "duplicate": "bool",
  "message": str
}
```

# 2. 메인 페이지

## 🟢사용자 포스트

/posts/:id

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

/calendar/:id

### 🟢get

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
  "data": {
    "date" : [
      ["2020-01-01", "2020-01-02", "2020-02-01", "2020-02-02", "2020-03-01", "2020-03-02"]
    ]
    "startedAt" : "2020-00-00",
  },
  "message": "str"
}
```

## 팔로잉 목록 불러오기

/follow/main

### 🟢🟡🔴get

- parameters

```json
{
  "googleId": "string"
}
```

- response

```json
{
  "success": "bool",
  "data": {
    "userList": [
      {
        "userNickname": "str",
        "today": "bool"
      },
      {
        ...
      }
    ]
  },
  "message": "str"
}
```

## 포스트 타이틀 불러오기

/titles/:id

### 🟢get

- parameters

```json
{
  "date": "date"
}
```

- response

```json
{
  "success": "bool",
  "data": {
    "title": "str"
  },
  "message": "str"
}
```

### 🟢post

- parameters

````json
{
  "googleId": "str",
  "title": "str"
}
````

- response

```json
{
  "success": "bool",
  "message": "str"
}
```



# 3. 포스트 페이지

## 🟢포스트 업로드

/posts/:id

### post

- parameters

```json
{
  "googleId": "str",
  "textContent": "str",
  "tagArr": ["str", "..."]
}
```

- response

```json
{
  "success": "bool",
  "message": "str"
}
```

# 4. 검색 페이지

## 둘러보기

/explore

### 🟢🟡🔴get

- parameters

```json
{
}
```

- response

```json
{
  "success": "bool",
  "data": {
    "posts": [ //latest 순
      {
        "nickname": "str",
        "userPostTitle": "str",
        "createdAt": "str",
        "imageUrl": "str",
        "textContent": "str",
        "tagArr": "str"
      },
      {
        ...
      }
    ]
  },
  "message": "str"
}
```



# 5. 프로필 페이지

## 팔로잉/팔로워 숫자 불러오기

/follow/count/:id

### 🟢🟡🔴get

- parameters

```json
{
}
```

- response

```json
{
  "success": "bool",
  "data": {
    "following": "number",
    "follower": "number"
  },
  "message": "str"
}
```



## 유저 대표 태그

/users/:id/tag

### 🟢get

- parameters

```json
{
}
```

- response

```json
{
  "success": "bool",
  "data": {
    "tagArr": [{
        "tagName": "다이어트",
        "tagId" : 1,
      },
      ...
    ]
  },
  "message": "str"
}
```

### 🟢post

- parameters

```json
{
  "googleId": "str",
  "tag": "str"
}
```

- response

```json
{
  "success": "bool",
  "message": "str"
}
```

/users/:id/tag/:tagId

### 🟢delete

- parameters

```json
{
  "googleId": "str",
  "tagId": "str"
}
```

- response

```json
{
  "success": "bool",
  "message": "str"
}
```

## 유저 프로필사진

/users/:id/profileImg

### 🟢get

- parameters

```json
{
}
```

- response

```json
{
  "success": "bool",
  "data": {
    "imgUrl": "str"
  },
  "message": "str"
}
```
### 🟢post

- parameters

```json
{
  "googleId": "str",
  "imgUrl": "str"
}
```

- response

```json
{
  "success": "bool",
  "data": {
    "imgUrl": "str"
  }
  "message": "str"
}
```
