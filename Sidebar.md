```html
    <nav class="main-menu main-menu__hidden">
      <ul>

        <li>
          <a href="/dashboard.html"> <i class="fa-solid fa-grip fa-xl"></i>Дашборд </a>
        </li>

        <li>
          <a href="/tests.html"> <i class="fa-solid fa-chart-simple fa-xl"></i>А/Б тесты </a>
        </li>

        <li>
          <a href="/dialogConstructor.html">
            <i class="fa-solid fa-palette fa-xl"></i>Дизайнер Диалогов
          </a>
        </li>

        <li>
          <a class="active" href="/chat.html"> <i class="fa-solid fa-comments fa-xl"></i>Чат с Астрой </a>
        </li>

        <li>
          <details>
            <summary>Задания</summary>
            <div class="submenu">
              <ul>
                <li><a href="/task1.html">Задание #1</a></li>
                <li><a class="active" href="/task2.html">Задание #2</a></li>
              </ul>
            </div>
          </details>
        </li>

      </ul>
    </nav>
```


Активный элемент устанавливается классом active на тэг `<a>`

Для примера установил на два элемента. (Но предполагается что активный элемент должен быть один)

`<a class="active" href="/chat.html"> <i class="fa-solid fa-comments fa-xl"></i>Чат с Астрой </a>`

`<li><a class="active" href="/task2.html">Задание #2</a></li>`


------

Блок Sidebar следует сразу за header. (Возможно удобнее будет их размещать в одном шаблоне)

