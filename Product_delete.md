## Response
#### Success
```json
{
"success": true,
"response": "작품 삭제 성공",
"apiError": null
} 
```
#### Fail
```json
{
"success": false,
"response": null,
"apiError": {
    "message": "존재하지 않는 작품은 삭제할 수 없습니다.",
    "status": 404
}}
```