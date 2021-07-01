# /todo/<<pk:int>> `DELETE` - Xóa một todo

## **HTTP/1.1 DELETE** ```/api/v1/todo/<pk:int>```

* *Permission*: ```everyone```
* *Require Logged In*: ```true```
* *Require*: `status != "COMPLETE"`

### Parameter:

| Field   | Method | Type | Description             | Required                           |
|---------|--------|------|-------------------------|------------------------------------|

### Success 200:

| Field    | Type         | Description                  |
| -------- | ------------ | ---------------------------- |
| status   | string       | Trạng thái                   |
| message  | string       | Thông báo chi tiết           |

### Example:

```json
{
    "status": "success",
    "message": "Delete task successfully"
}
```