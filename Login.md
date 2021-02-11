## Request 
data:[{  
 “email”:”abc1234",  
“password”:”1234”,  
}]

## Response
#### Success{
"success": true,  
"response": {

     Header "jwt-auth-token" : "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzI"  
    "data": {  

        "id": 14,  
        "email": "abc1234",  
        "name": "abc",    
        "password": "1234",  
        "tel": "010-0000-0000",  
        "regDate": "2021-02-07T15:41:41.810657",  
        "point": 0,  
        "writerFlag": false,  
        "addressList": []  

    },  
    "status": true  
},  
"apiError": null  }

#### Fail{
"success": false,  
"response": "null",  
"apiError":"~~~~~~~~"  
}