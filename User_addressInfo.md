## Response
#### Success
```json
{
    "success": true,
    "response": [
        {
            "id": 1,
            "name": "주소1",
            "phone": "010231221121",
            "zipcode": "123532",
            "addressMain": "주소1121",
            "addressSub": "세부주소111"
        },
        {
            "id": 2,
            "name": "주소2",
            "phone": "01023122121",
            "zipcode": "22",
            "addressMain": "주소22",
            "addressSub": "세부주소221"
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
        "message":"Unable to read JSON value: ~~",
        "status": 500
    }
}
```