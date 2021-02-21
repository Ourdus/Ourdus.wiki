## Response
#### Success

```json
{
    "success": true,
    "response": [
        {
            "id": 11,
            "name": "product11_by_test1",
            "price": 0,
            "rate": 0,
            "review": 0,
            "hit": 0,
            "purchase": 0,
            "info": null,
            "categoryId": 1,
            "categoryName": "음료",
            "authorId": 11,
            "authorName": "test2",
            "optionNum": 0,
            "commentList": []
        },
        {
            "id": 12,
            "name": "product12_by_test1",
            "price": 0,
            "rate": 0,
            "review": 0,
            "hit": 0,
            "purchase": 0,
            "info": "작품내용입니다.",
            "categoryId": 1,
            "categoryName": "음료",
            "authorId": 12,
            "authorName": "test2",
            "optionNum": 0,
            "commentList": []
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
    "message": "Page index must not be less than zero!",  
    "status": 500  
}}
```