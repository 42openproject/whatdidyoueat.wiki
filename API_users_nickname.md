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