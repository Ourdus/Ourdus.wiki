## Request 
```json
"data": [{
 "tel":"01012345678"
}] 
```
## Response
#### Success 
```json
{
"success": true,
"response": "test1@gmail.com",
"apiError": null
} 
```

#### Fail
```json
{
"success": false,
"response": null,
"apiError": {
    "message": "No value present",
    "status": 404
}}
```