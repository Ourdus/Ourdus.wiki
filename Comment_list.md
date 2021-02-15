## Response
#### Success

```json
{
    "success": true,
    "response": [
        {
            "id": 1,
            "content": "great",
            "userName": "test0",
            "userId": 1
        },
        {
            "id": 2,
            "content": "wonderful",
            "userName": "test0",
            "userId": 1
        },
        {
            "id": 5,
            "content": "i like this",
            "userName": "test1",
            "userId": 2
        }
    ],
    "apiError": null
}
```

#### Fail
```json
{
    "success": false,
    "response": null,
    "apiError": {
        "message": "해당하는 작품이 없습니다.",
        "status": 404
    }
}
```