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

| Field    | Type   | Description        |
| -------- | ------ | ------------------ |
| status   | string | Trạng thái         |
| message  | string | Thông báo chi tiết |

### Example:

```json
{
    "status": "success",
    "message": "Login successfully"
}
```