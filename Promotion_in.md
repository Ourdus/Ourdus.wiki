## Request 
```json
{
  "description": "string",
  "end_date": "2021-02-16T11:39:39.209Z",
  "id": 0,
  "image": "string",
  "name": "string",
  "start_date": "2021-02-16T11:39:39.209Z"
}
```

## Response
#### Success
```json
{
  "success": true,
  "response": {
    "id": 0,
    "name": "string",
    "description": "string",
    "start_date": "2021-02-16T11:39:39.209",
    "end_date": "2021-02-16T11:39:39.209",
    "image": "string"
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
    "message": "error message",
    "status": 404
}}
```