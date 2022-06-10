Получить данные для чарта

`POST /api/v1/chart.get`

тело запроса:
```json
{
  "start": 1652227681587,
  "end": 1654819640158,
  "chart_name": "bot_1"
}
```

* start и end - временные рамки для графа. Timestamp
* chart_name - условное название графа






Ответ:
```json

[
  {
    "position": "2022-5-10",
    "name": "indicator_1",
    "value": 0.109085
  }
]
```

Массив элементов для отображения
* name - название метрики (линии на графе)
* position - строка с позицией значения по шкале x
* value - число. Значение по шкале y

-----

Пример:

<img width="995" alt="image" src="https://user-images.githubusercontent.com/17089422/172990593-a68a1099-174b-483c-ba7d-6118bed2e23d.png">

Хотим сделать график.
Назовем его comparing-chart (будет использоваться при запросе)
Тело запроса будет с таким параметрами
```
chart_name: "comparing-chart"
end: 1654808400000
start: 1654549200000
```

Ответ будет таким
```json
[
    {
        "position": "2022-6-7",
        "value": 707.6900951457366,
        "name": "quality_indicator"
    },
    {
        "position": "2022-6-7",
        "value": 73.27435824750151,
        "name": "indicator_speed"
    },
    {
        "position": "2022-6-7",
        "value": 66.0760744946196,
        "name": "indicator_level"
    },
    {
        "position": "2022-6-8",
        "value": 585.2723841837546,
        "name": "quality_indicator"
    },
    {
        "position": "2022-6-8",
        "value": 980.677663577562,
        "name": "indicator_speed"
    },
    {
        "position": "2022-6-8",
        "value": 761.7661722121259,
        "name": "indicator_level"
    },
    {
        "position": "2022-6-9",
        "value": 819.1846464317363,
        "name": "quality_indicator"
    },
    {
        "position": "2022-6-9",
        "value": 19.216595457129728,
        "name": "indicator_speed"
    },
    {
        "position": "2022-6-9",
        "value": 510.0111852353084,
        "name": "indicator_level"
    },
    {
        "position": "2022-6-10",
        "value": 664.3869962897182,
        "name": "quality_indicator"
    },
    {
        "position": "2022-6-10",
        "value": 550.7291105337555,
        "name": "indicator_speed"
    },
    {
        "position": "2022-6-10",
        "value": 407.8579484979463,
        "name": "indicator_level"
    },
]
```

Если у нас есть какая-то position (например 2022-6-7), то для этой позиции должны быть данные по всем линиям.

position - может быть какой угодно строкой. Она может описывать день, и быть как в примере "2022-6-7".
Может быть датой со временем, например "2022-6-7 12:22". или просто порядковым номером "1", "2", "3". Или буквами "а" "а1", "b"...

Элементы которые идут первыми в массиве отображаются слева, а те что идут следом будут отображаться вправо по графику.


Далее нам нужно эти данные отобразить на странице.
Для этого берем шаблон графика, и внедряем его в страницу.

```html
    <div class="chart-container" data-chart-name="comparing-chart">
        <div class="chart">
          <div class="chart-panel">
            <h4>Сравнительный график</h4>

            <div class="dates-inputs">
              <span>С</span>
              <input type="date" name="start" />
              <span>по</span>
              <input type="date" name="end" />
            </div>

            <div class="period">
              <button type="button" data-time="1" class="btn btn-outline-dark">1d</button>
              <button type="button" data-time="7" class="btn btn-outline-dark">7d</button>
              <button type="button" data-time="30" class="btn btn-outline-dark">30d</button>
              <button type="button" data-time="90" class="btn btn-outline-dark">90d</button>
            </div>

            <div class="legend"></div>
          </div>

          <canvas class="line-chart"></canvas>
        </div>

        <div class="indicators">
          <div class="indicator-button">
            <input
              type="checkbox"
              class="form-check-input mt-0"
              name="indicator_level"
              id="indicator_level_id"
            />
            <label for="indicator_level_id">
              <h4>Level line</h4>
              <span>243</span>
            </label>
          </div>

          <div class="indicator-button">
            <input
              type="checkbox"
              class="form-check-input mt-0"
              checked
              name="indicator_speed"
              id="indicator_speed_id"
            />
            <label for="indicator_speed_id">
              <h4>Speed line</h4>
            </label>
          </div>

          <div class="indicator-button">
            <input
              type="checkbox"
              class="form-check-input mt-0"
              name="quality_indicator"
              id="quality_indicator_id"
            />
            <label for="quality_indicator_id">
              <h4>Quality line</h4>
            </label>
          </div>
        </div>
      </div>
```

`<div class="chart-container" data-chart-name="comparing-chart">` тут нужно указать название графика = comparing-chart (будет отправляться на сервер.)



В блоке .indicators размещаем те линии которые хотим отображать (Бэкэнд может возвращать много линий. в разметке мы указываем те, с которыми хотим работать)

```html
          <div class="indicator-button">
            <input
              type="checkbox"
              class="form-check-input mt-0"
              checked // если оставить этот атрибут, то по умолчанию эта линия будет отображаться сразу при загрузке страницы
              name="indicator_speed" // название линии которое приходит по backend api. Нужно его руками прописать
              id="indicator_speed_id" // рандомный айди.. главное чтобы совпадал с <label for="indicator_speed_id">
            />
            <label for="indicator_speed_id">
              <h4>Speed line</h4> // Название линии в человеческом виде. 
                // Можно ещё после h4 добавить <span>с какойнить полезной информацией</span>
            </label>
          </div>
```


После этого, js будет сам отправлять на сервер нужные запросы с разными start end временными метками. (что выберет пользователь)

-----

Примеры есть файлах `dashboard.html` `tests.html`
