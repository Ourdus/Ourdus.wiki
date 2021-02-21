## Response
#### Success
```json
{
    "success": true,
    "response": {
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