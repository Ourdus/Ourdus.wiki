* 리뷰를 저장할 때 주의할 점
: rate는 ```일반 별점X10```입니다. ```별점 5점 == rate 50```

## Request
```
{
    "content": "저장할 리뷰 내용",
    "rate": 50,
    "productId": 3,
    "orderDetailId": 4,
    "userId": 2
}
```

## Response
```
{
    "success": true,
    "response": {
        "id": 3,
        "content": "저장할 리뷰 내용",
        "date": "2021-02-20T23:36:57.5433563",
        "rate": 50,
        "productId": 3,
        "orderDetailId": 4,
        "userId": 2
    },
    "apiError": null
}
```