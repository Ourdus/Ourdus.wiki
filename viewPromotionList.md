## Response
#### Success
```json
{
  "success": true,
  "response": [
    {
      "id": 1,
      "name": "first",
      "description": "discount",
      "start_date": "2021-02-16T20:29:11.952897",
      "end_date": "2021-02-16T20:29:11.952897",
      "image": null
    },
    {
      "id": 2,
      "name": "second",
      "description": "discount",
      "start_date": "2021-02-16T20:29:11.952897",
      "end_date": "2021-02-16T20:29:11.952897",
      "image": null
    },
    {
      "id": 3,
      "name": "third",
      "description": "discount",
      "start_date": "2021-02-16T20:29:11.953894",
      "end_date": "2021-02-16T20:29:11.953894",
      "image": null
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
    "message": "error message",
    "status": 404
}}
```