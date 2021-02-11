## Request 
```json
"data": [{
 "email":"test0@gmail.com",
 "tel":"01012345678"
}]
```
## Response
#### Success
```json
{  
"success": true,  
"response": "1111", 
"apiError": null  
}
```
#### Fail
```json
{  
"response": null,  
"apiError": {  
    "message": "~~~",  
    "status": 500  
}}
```