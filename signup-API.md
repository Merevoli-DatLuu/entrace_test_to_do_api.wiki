# /auth/signup - Đăng kí tài khoản người dùng mới

## **HTTP/1.1 POST** ```/api/v1/auth/signup```

* *Permission*: ```everyone```
* *Require Logged In*: ```false```

### Parameter:

| Field     | Method | Type   | Description       | Required                |
|-----------|--------|--------|-------------------|------------------------ |
| username  | POST   | string | Tên tài khoản     | *                       |
| password  | POST   | string | Mật khẩu          | *                       |
| password2 | POST   | string | Mât khẩu xác nhận | * và trùng với password |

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