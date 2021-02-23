## Request 
```json
data:[{  
"email":"abc1234",
"password":"1234" 
}]
```

## Response
* token 정보는 Header와 data 둘다 보내준다.

#### Success

```json
Header { "jwt-auth-token":"eyJ0eXAiOiJKV1QiLCJhbGciOi~~"  }
{
    "success": true,
    "response": {
        "data": "eyJ0eXAiOiJKV1QiLCJhbGciOi~~",
        "User": {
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
           },
        ]
       },
       "status": true
       }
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