## Request
```
{
  "bookingId": 1,
  "classId": 1,
  "userId": 2
}
```

## Response
#### Success
```
{
    "success": true,
    "response": {
        "id": 3,
        "content": "저장할 리뷰 내용",
        "date": "2021-02-20T23:36:57.5433563",
        "rate": 50,
        "productId": 3,
        "orderDetailId": 4,
        "userId": 2
    },
    "apiError": null
}
```
#### Fail
```
{
  "success": false,
  "response": null,
  "apiError": {
    "message": "No value present",
    "status": 404
  }
}
```