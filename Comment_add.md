## Request 
```json
{
  "bookingId": 3,
  "classId": 3,
  "userId": 9
}
```

## Response
#### Success
```json
{
  "success": true,
  "response": "오프라인 클래스 주문 성공",
  "apiError": null
}
```
#### Fail
```json
{
    "success": false,
    "response": null,
    "apiError": {
        "message": "~~",
        "status": 500
    }
}
```