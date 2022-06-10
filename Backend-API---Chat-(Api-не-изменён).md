## Chat API (Api не изменён)

Отправка сообщения чат-боту 

Запрос:
`POST /api/v1/chat.message` Тело запроса в формате json

```json
{
  "message": "Привет!"
}
```


Ответ:
```json
{
  "response": {
    "text": "Hi! I am very glad to see you! What are we going to talk about?",
    "message_id": 1
  }
}

```
_Изменений по предоставленному API нет_




