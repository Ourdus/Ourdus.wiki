## Response
```
{
    "success": true,
    "response": {
        "childOption": [
            {
                "id": 1,
                "parentId": 1,
                "name": "1큰옵션의작은옵션1",
                "price": 500
            },
            {
                "id": 2,
                "parentId": 1,
                "name": "1큰옵션의작은옵션2",
                "price": 1000
            },
            {
                "id": 6,
                "parentId": 5,
                "name": "큰옵션1에 넣는 작은옵션1",
                "price": 500
            },
            {
                "id": 7,
                "parentId": 5,
                "name": "큰옵션1에 넣는 작은옵션2",
                "price": 1000
            },
            {
                "id": 8,
                "parentId": 6,
                "name": "큰옵션2에 넣는 작은옵션1",
                "price": 5000
            }
        ],
        "parentOption": [
            {
                "id": 1,
                "productId": 1,
                "name": "1큰옵션1"
            },
            {
                "id": 2,
                "productId": 1,
                "name": "1큰옵션2"
            },
            {
                "id": 5,
                "productId": 1,
                "name": "1에 넣는옵션1"
            },
            {
                "id": 6,
                "productId": 1,
                "name": "1에 넣는옵션2"
            },
            {
                "id": 7,
                "productId": 1,
                "name": "1에 넣는옵션3"
            }
        ]
    },
    "apiError": null
}
```