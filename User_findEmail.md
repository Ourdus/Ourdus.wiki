## Request 
"data": [{
 "tel":"01012345678"
}] 

## Response

#### Success 
{
"success": true,
"response": "test1@gmail.com",
"apiError": null
} 

#### Fail
{
"success": false,
"response": null,
"apiError": {
    "message": "No value present",
    "status": 404
}
}