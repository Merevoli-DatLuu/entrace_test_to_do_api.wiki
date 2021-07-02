# /todo/<<pk:int>> `POST` - Assign todo cho một user chỉ định

## **HTTP/1.1 POST** ```/api/v1/todo/<pk:int>```

* *Permission*: ```everyone```
* *Require Logged In*: ```true```

### Parameter:

| Field   | Method | Type | Description             | Required                           |
|---------|--------|------|-------------------------|------------------------------------|
| user_id | POST   | int  | id của user muốn assign | * và phải khác user đang đăng nhập |

### Success 200:

| Field    | Type         | Description                  |
| -------- | ------------ | ---------------------------- |
| status   | string       | Trạng thái                   |
| message  | string       | Thông báo chi tiết           |

### Example:

```json
{
    "status": "success",
    "message": "Assign user successfully"
}
```