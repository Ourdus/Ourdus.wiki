## Request
```json
Header:[{  
"jwt-auth-token" : "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzI(지금 접속한 유저의 토큰)"  
}]
```

## Response
```json
{
    "success": true,
    "response": {
        "userId": 1,
        "userName": "test0",
        "userPhone": "01011112222",
        "addressDTOList": [
            {
                "id": 1,
                "name": "주소1",
                "phone": "010231221121",
                "zipcode": "123532",
                "addressMain": "주소1121",
                "addressSub": "세부주소111"
            },
            {
                "id": 2,
                "name": "주소2",
                "phone": "01023122121",
                "zipcode": "22",
                "addressMain": "주소22",
                "addressSub": "세부주소221"
            }
        ]
    },
    "apiError": null
}
```
