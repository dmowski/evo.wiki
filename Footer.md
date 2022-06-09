Блок для основных страниц:
```html
    <script type="module" src="./js/main.js"></script>
  </body>
</html>
```

Для страницы конструктора графов нужен немного другой footer
```html
    <script type="module" src="./js/main.js"></script>
    <script src="./js/dist/graphConstructor.js"></script>
  </body>
</html>
```

graphConstructor.js достаточно большой файл (примерно 2мб)
и поэтому лучше загружать его только для конструктора диалогов

-----

Можно конечно подключать этот файл на все страницы, но возможно будут замедление работы других страниц
