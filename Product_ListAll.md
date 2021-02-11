## Response
#### Success

```json
{
"success": true,
"response": [ 
{  
        "id": 1,  
        "name": "product1_by_test0",  
        "price": 0,  
        "rate": 0,  
        "review": 0,  
        "hit": 0,  
        "purchase": 0,  
        "categoryId": 1,  
        "categoryName": "음료",  
        "authorId": 1,  
        "authorName": "test0",  
        "optionNum": 0  
    },{  
        "id": 2,  
        "name": "product2_by_test1",  
        "price": 0,  
        "rate": 0,  
        "review": 0,   
        "hit": 0,    
        "purchase": 0,  
        "categoryId": 2,  
        "categoryName": "디저트",  
        "authorId": 2,  
        "authorName": "test1",  
        "optionNum": 0  
    }  
],  
"apiError": null  
} } 
```  
 
#### Fail
```json
{  
"success": false,  
"response": null,  
"apiError": {  
    "message": "Page index must not be less than zero!",  
    "status": 500  
}}
```