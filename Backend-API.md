## Chat API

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





## Graph API

***

### Данные для чарта

Запрос:
GET /api/v1/chart.get

```json
{
"data": {
    "start": "2022-03-01", //начальная дата
    "end": "2022-06-01", //конечная дата (между начальной и конечной датой всегда промежуток в 3 месяца
    "linesNames": ["line1", "line2"] //В массиве передаются название линий, данные для которых нужно прислать
  }
}  
```
Ответ:
``` json
{
  "сhart": [
    {
      "date": "2022-03-01",
      "lines": {
        "line1": {
          "index1": 0.109085,
          "index2": 0.114064,
          "index3": 0.24928
        },
        "line2": {
          "index1": 0.109085,
          "index2": 0.114064,
          "index3": 0.24928
        }
      }
    },
    {
      "date": "2022-03-02",
      "lines": {
        "line1": {
          "index1": 0.109085,
          "index2": 0.114064,
          "index3": 0.24928
        },
        "line2": {
          "index1": 0.109085,
          "index2": 0.114064,
          "index3": 0.24928
        }
      }
    },
    ...,
    {
      "date": "2022-06-01",
      "lines": {
        "line1": {
          "index1": 0.109085,
          "index2": 0.114064,
          "index3": 0.24928
        },
        "line2": {
          "index1": 0.109085,
          "index2": 0.114064,
          "index3": 0.24928
        }
      }
    }
  ]
}
```  

## Dialog constructor
### Отправка диалогового скрипта:

POST api/v1/dialo_graph.update

`{`  
    `"id": 1,`  
    `"title": "Заголовок диалогового графа",`  
    `"graph": [`  
        `{`  
            `"node_type": "intent",`  
            `"node_name": "greet",`  
            `"node_content": "hey\nhey there\nhello\nhi\ngood morning",`  
            `"node_links": ["greet"],`  
            `"node_views": 0,`  
            `"position_x": 10,`  
            `"position_y": 10`  
        `},`  
        `{`  
            `"node_type": "skill",`  
            `"node_name": "greet",`  
            `"node_content": "hey\nhey there\nhello\nhi\ngood morning",`  
            `"node_links": [],`  
            `"node_views": 0,`  
            `"position_x": 10,`  
            `"position_y": 10`  
        `}`  
    `]`  
`}`  

-------

_Параметры:_  
    id - идентификатор диалогового скрипта (графа). Их может быть несколько. Задаётся системой. Если создан новый скрипт, id=0.  
    title - заголовок скрипта   
    graph - диалоговый граф (скрипт). Состоит из массива нод.  
    node_type - тип ноды: "intent" или "skill". Тип последующей ноды должен отличаться от типа текущей ноды. Т.е. после ноды "intent" обязательно идёт одна или несколько нод типа "skill".  
    node_name - имя ноды, произвольное название, но для каждого типа ноды названия должны быть уникальными. Т.е. не может быть в диалоговом скрипте две ноды с типом "intent" и именем "greet". Но могут быть две ноды с именем "greet" и разными типами - "intent" и "skill".  
    node_content - реплики пользователя или бота, разделённые переводом каретки.  
    node_links - ссылки из данной ноды на другие ноды. (Это те самые стрелочки). Ссылок может быть от 0 до сколько угодно большого количества. Главное условие - типы последующих нод должны быть иными.  
    node_views - "Срабатывания" данной ноды при общении бота с пользователем. Пока оставляем как 0.  
    position_x  
    position_y  

### Запрос диалогового скрипта для просмотра / редактирования

GET api/v1/dialo_graph.get

`req.json(`  
`{"graph_id": 1}`  
`)`
  
 `res.json({`  
    `id: 1,`  
    `title: "Заголовок диалогового графа",`  
    `graph: [`  
      `{`  
        `node_type: "intent",`  
        `node_name: "greet",`  
        `node_content: "hey\nhey there\nhello\nhi\ngood morning",`  
        `node_links: ["greet"],`  
        `node_views: 0,`  
        `position_x: 100,`  
        `position_y: 100`  
      `},`  
      `{`  
        `node_type: "skill",`  
        `node_name: "greet",`  
        `node_content: "hey\nhey there\nhello\nhi\ngood morning",`  
        `node_links: [],`  
        `node_views: 0,`  
        `position_x: 300,`  
        `position_y: 300`  
      `},`  
    `],`  
  `});`  



### Список имеющихся на сервере графов

GET api/v1/dialo_graph.list

`res.json({`  
    `graph_list: [`  
      `{`  
        `id: 1,`  
        `title: "Диалоговый скрипт 1",`  
      `},`  
      `{`  
        `id: 2,`  
        `title: "Диалоговый скрипт 2",`  
      `},`  
    `],`  
  `});`  