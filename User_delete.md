## Request 
```json
data:[{  
"jwt-auth-token" : "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzI(지금 접속한 유저의 토큰)"  
}]
```
## Response
#### Success
```json
{  
  "success":"true",    
  "response": "delete success",  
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