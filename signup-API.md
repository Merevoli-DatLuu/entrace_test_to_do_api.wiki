# /auth/signup - Đăng kí tài khoản người dùng mới

## **HTTP/1.1 GET** ```/api/v1/auth/signup```

* *Permission*: ```everyone```
* *Require Logged In*: ```false```

### Parameter:

| Field     | Method | Type   | Description       | Required                |
|-----------|--------|--------|-------------------|------------------------ |
| username  | GET    | string | Tên tài khoản     | *                       |
| password  | GET    | string | Mật khẩu          | *                       |
| password2 | GET    | string | Mât khẩu xác nhận | * và trùng với password |

### Success 200:

| Field    | Type   | Description        |
| -------- | ------ | ------------------ |
| status   | string | Trạng thái         |
| message  | string | Thông báo chi tiết |

### Example:

```json
{
    "status": "success",
    "message": "Register successful!"
}
```