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