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
    "response": {
        "id": 1,
        "email": "test0@gmail.com",
        "name": "test0",
        "password": "0000",
        "tel": "01011112222",
        "regDate": "2021-02-12T00:35:30.58723",
        "point": 0,
        "writerFlag": false,
        "addressList": [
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

#### Fail
```json
{
"success": false,  
"response": "null",  
"apiError":"~~~~~~~~"  
}
```