## Request 
```json
data:[{
"content":"this product is fantastic~~"
}]
```

## Response
#### Success
```json
{
    "success": true,
    "response": {
        "id": 1,
        "content": "great",
        "userName": "test0"
    },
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