#### Обновление графа (Есть изменения):

Добавлены поля для хранения координат "x" и "y" в графе для сохранения их расположения:
* position_x
* position_y


POST `api/v1/dialo_graph.update`

``` json
{
  "id": 1,
  "title": "Заголовок диалогового графа",
  "graph": [
    {
      "node_type": "intent",
      "node_name": "greet",
      "node_content": "hey\nhey there\nhello\nhi\ngood morning",
      "node_links": [
        "greet"
      ],
      "node_views": 0,
      "position_x": 10,
      "position_y": 10
    },
    {
      "node_type": "skill",
      "node_name": "greet",
      "node_content": "hey\nhey there\nhello\nhi\ngood morning",
      "node_links": [],
      "node_views": 0,
      "position_x": 10,
      "position_y": 10
    }
  ]
}
```

_Параметры:_  
* id - идентификатор диалогового скрипта (графа). Их может быть несколько. Задаётся системой. Если создан новый скрипт, id=0.  
* title - заголовок скрипта   
* graph - диалоговый граф (скрипт). Состоит из массива нод.  
* node_type - тип ноды: "intent" или "skill". Тип последующей ноды должен отличаться от типа текущей ноды. Т.е. после ноды "intent" обязательно идёт одна или несколько нод типа "skill".  
* node_name - имя ноды, произвольное название, но для каждого типа ноды названия должны быть уникальными. Т.е. не может быть в диалоговом скрипте две ноды с типом "intent" и именем "greet". Но могут быть две ноды с именем "greet" и разными типами - "intent" и "skill".  
* node_content - реплики пользователя или бота, разделённые переводом каретки.  
* node_links - ссылки из данной ноды на другие ноды. (Это те самые стрелочки). Ссылок может быть от 0 до сколько угодно большого количества. Главное условие - типы последующих нод должны быть иными.  
* node_views - "Срабатывания" данной ноды при общении бота с пользователем. Пока оставляем как 0.  
* position_x - Координата по оси X
* position_y - Координата по оси Y



#### Запрос графа

`GET api/v1/dialo_graph.get`

Запрос:
```json
{
    "graph_id": 1
}
```

Ответ:

```json
{
  "id": 1,
  "title": "Заголовок диалогового графа",
  "graph": [
    {
      "node_type": "intent",
      "node_name": "greet",
      "node_content": "hey\nhey there\nhello\nhi\ngood morning",
      "node_links": [
        "greet"
      ],
      "node_views": 0,
      "position_x": 100,
      "position_y": 100
    },
    {
      "node_type": "skill",
      "node_name": "greet",
      "node_content": "hey\nhey there\nhello\nhi\ngood morning",
      "node_links": [],
      "node_views": 0,
      "position_x": 300,
      "position_y": 300
    }
  ]
}
```


#### Список графов имеющихся на сервере графов

`GET api/v1/dialo_graph.list`

Ответ:

```json  
{
  "graph_list": [
    {
      "id": 1,
      "title": "Диалоговый скрипт 1"
    },
    {
      "id": 2,
      "title": "Диалоговый скрипт 2"
    }
  ]
}
```