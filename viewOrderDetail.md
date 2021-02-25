## Request
```json
Header:[{  
"jwt-auth-token" : "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzI(지금 접속한 유저의 토큰)"  
}]
```


## Response
```json
{
    "success": true,
    "response": {
        "id": 2,
        "orderDate": "2021-02-25T13:48:25.127073",
        "price": 1000,
        "account": "무통장입금",
        "orderDetailDTOs": [
            {
                "id": 4,
                "orderId": 2,
                "authorId": 3,
                "authorName": "test2",
                "productId": 3,
                "productName": "product3_by_test1",
                "optionInfo": "옵션1과옵션2를선택",
                "productNum": 5,
                "productDetailPrice": 500
            },
            {
                "id": 5,
                "orderId": 2,
                "authorId": 1,
                "authorName": "test0",
                "productId": 1,
                "productName": "product1_by_test0",
                "optionInfo": "옵션1과옵션2를선택",
                "productNum": 5,
                "productDetailPrice": 500
            }
        ],
        "addressDTO": {
            "id": 3,
            "name": "주소1",
            "phone": "010231221121",
            "zipcode": "123532",
            "addressMain": "주소1121",
            "addressSub": "세부주소111"
        }
    },
    "apiError": null
}
```