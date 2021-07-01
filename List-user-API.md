# /user `GET` - Lấy danh sách thông tin các user

## **HTTP/1.1 GET** ```/api/v1/user```

* *Permission*: ```everyone```
* *Require Logged In*: ```true```

### Parameter:

| Field              | Method | Type   | Description             | Required                               |
|--------------------|--------|--------|-------------------------|--------------------------------------- |

### Success 200:

| Field    | Type         | Description                  |
| -------- | ------------ | ---------------------------- |
| status   | string       | Trạng thái                   |
| message  | string       | Thông báo chi tiết           |
| data     | array <user> | Thông tin của các user       |

### Example:

```json
{
    "status": "success",
    "message": "get all users successfully",
    "data": [
        {
            "id": 1,
            "password": "pbkdf2_sha256$260000$YPjFAAsKwxMGyS7zzk6ALo$W+Qdxwj6v9H5tb2AvY6Xs2TBzx+QO14NTzpZnlJ5aiI=",
            "last_login": "2021-07-01T09:50:13.932483Z",
            "is_superuser": true,
            "username": "admin",
            "first_name": "",
            "last_name": "",
            "email": "",
            "is_staff": true,
            "is_active": true,
            "date_joined": "2021-07-01T09:50:07.298104Z",
            "groups": [],
            "user_permissions": []
        },
        {
            "id": 2,
            "password": "pbkdf2_sha256$260000$Lal9AAg8r6sZq8yTBt9nm9$aseXDyxjZ9j/5BY67vKTt473SKTSD85lq1mUNQzRNis=",
            "last_login": null,
            "is_superuser": false,
            "username": "user1",
            "first_name": "",
            "last_name": "",
            "email": "",
            "is_staff": false,
            "is_active": true,
            "date_joined": "2021-07-01T13:20:39.665634Z",
            "groups": [],
            "user_permissions": []
        },
        {
            "id": 3,
            "password": "pbkdf2_sha256$260000$l8ZZVsCgrbrX4jyehteurw$YxgF8FpdjEgHf+1UaOKWb2B8w1VGGp6GR5svn3/qsvc=",
            "last_login": null,
            "is_superuser": false,
            "username": "user2",
            "first_name": "",
            "last_name": "",
            "email": "",
            "is_staff": false,
            "is_active": true,
            "date_joined": "2021-07-01T13:22:01.989342Z",
            "groups": [],
            "user_permissions": []
        },
        {
            "id": 4,
            "password": "pbkdf2_sha256$260000$SGu1Wh1j2Eut8a5ywky30E$h2XM9gHZYdfHD8TJK2cWyP53Ov2ZIlKLwGQPtoQjSEw=",
            "last_login": null,
            "is_superuser": false,
            "username": "user3",
            "first_name": "",
            "last_name": "",
            "email": "",
            "is_staff": false,
            "is_active": true,
            "date_joined": "2021-07-01T13:22:06.056575Z",
            "groups": [],
            "user_permissions": []
        }
    ]
}
```