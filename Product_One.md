## Response
#### Success
```json
{
"success": true,
"response": {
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
},
    "apiError": null 
}
```
#### Fail
```json
{
"success": false,
"response": null,
"apiError": {
    "message": "해당하는 작품 정보가 없습니다",
    "status": 404
}}
```