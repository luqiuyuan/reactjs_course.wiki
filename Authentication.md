用户登陆之后，可以在header的Authorization中加入如下json字符串：

```json
{
  "user_token": {
    "user_id": 1,
    "key": "user token key"
  },
}
```

required
* user_token (used only if the API requires logged-in users)
    * user_id
    * key

## statuses errors

STATUS | ERROR TYPE | DESC | EXAMPLE
-----|--------|--------|--------
bad request (400) | invalid_user_token | user token无效 | {"code":"invalid_user_token"}