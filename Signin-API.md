# /auth/signin - Đăng nhập tài khoản người dùng

## **HTTP/1.1 POST** ```/api/v1/auth/signin```

* *Permission*: ```everyone```
* *Require Logged In*: ```false```

### Parameter:

| Field     | Method | Type   | Description       | Required |
|-----------|--------|--------|-------------------|----------|
| username  | POST   | string | Tên tài khoản     | *        |
| password  | POST   | string | Mật khẩu          | *        |

### Success 200:

| Field    | Type   | Description                  |
| -------- | ------ | ---------------------------- |
| status   | string | Trạng thái                   |
| message  | string | Thông báo chi tiết           |
| data     | json   | access token & refresh token |

### Example:

```json
{
    "status": "success",
    "message": "Login successfully",
    "data": {
        "refresh_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ0b2tlbl90eXBlIjoicmVmcmVzaCIsImV4cCI6MTYyNTIzMjEzOSwianRpIjoiZWI2MzZlMDg1NWEyNGY4YWJmMmYyMTI3MDhlMjc0MTgiLCJ1c2VyX2lkIjozfQ.36DSzEicFddace09ugLDyD3dz89196A1pzp64E9pJpw",
        "access_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjI1MTQ5MzM5LCJqdGkiOiI3ODg4NDhkYTJhYjg0NmQzOWVhN2NmYTBiMWY5MzdmMCIsInVzZXJfaWQiOjN9.BxlX4d_GgwQUB7eBBxKfmYgLTud7kMvW8F8mjRHRUFM"
    }
}
```