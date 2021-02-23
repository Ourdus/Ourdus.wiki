## Response
#### Success
```json
{
    "success": true,
    "response": {
        "id": 2,
        "name": "product2_by_test1",
        "price": 0,
        "rate": 0,
        "review": 0,
        "hit": 0,
        "purchase": 0,
        "info": null,
        "categoryId": 2,
        "categoryName": "디저트",
        "authorId": 2,
        "authorName": "test1",
        "optionNum": 0,
        "commentList": [
            {
                "id": 4,
                "content": "두번째 작품 댓글1",
                "userName": "test0",
                "userId": 1
            },
            {
                "id": 5,
                "content": "두번째 작품 댓글2",
                "userName": "test1",
                "userId": 2
            }
        ],
        "reviewDTOList": [
            {
                "id": 1,
                "content": "쓸만해요",
                "date": "2021-02-23T18:15:49.690126",
                "rate": 50,
                "productId": 2,
                "orderDetailId": 2,
                "userId": 1,
                "userName": "test0"
            }
        ],
        "imageList": [
            "이미지4",
            "이미지5",
            "이미지6"
        ]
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