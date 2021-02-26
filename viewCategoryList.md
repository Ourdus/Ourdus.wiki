## Response
#### Success

```json
{
  "success": true,
  "response": [
    {
      "id": 1,
      "name": "fruit",
      "image": "image link"
    },
    {
      "id": 2,
      "name": "dessert",
      "image": "image link"
    }
  ],
  "apiError": null
}
```  
 
#### Fail
```json
{  
"success": false,  
"response": null,  
"apiError": {  
    "message": "error",  
    "status": 500  
}}
```