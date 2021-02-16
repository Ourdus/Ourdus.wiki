## Request  
```json
{
  "productId": 0,
  "promotionId": 0
}
```

## Response
#### Success
```json
{
  "apiError": {
    "message": "string",
    "status": 0
  },
  "response": {
    "id": 0,
    "product": {
      "author": {
        "addressList": [
          {
            "addressMain": "string",
            "addressSub": "string",
            "id": 0,
            "name": "string",
            "phone": "string",
            "zipcode": "string"
          }
        ],
        "email": "string",
        "id": 0,
        "name": "string",
        "password": "string",
        "point": 0,
        "regDate": "2021-02-16T11:35:19.328Z",
        "tel": "string",
        "writerFlag": true
      },
      "category": {
        "id": 0,
        "name": "string"
      },
      "hit": 0,
      "id": 0,
      "name": "string",
      "optionNum": 0,
      "price": 0,
      "purchase": 0,
      "rate": 0,
      "review": 0
    },
    "promotion": {
      "description": "string",
      "end_date": "2021-02-16T11:35:19.328Z",
      "id": 0,
      "image": "string",
      "name": "string",
      "start_date": "2021-02-16T11:35:19.328Z"
    }
  },
  "success": true
}
```
#### Fail
```json
{
"success": false,
"response": null,
"apiError": {
    "message": "error message",
    "status": 404
}}
```