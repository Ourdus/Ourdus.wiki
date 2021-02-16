## Request
```json
Header:[{  
"jwt-auth-token" : "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzI(지금 접속한 유저의 토큰)"  
}]
```

## Response
#### Success
```json
{
    "success": true,
    "response": "comment delete success",
    "apiError": null
}
```

#### Fail
```json
{
    "success": false,
    "response": null,
    "apiError": {
        "message": "comment delete fail",
        "status": 404
    }
}
```