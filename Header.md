header единый для всех страниц кроме авторизации. (Для авторизации полноценный отдельный шаблон.. У них только блок head совпадает)

```html
<!DOCTYPE html>
<html lang="en" xmlns="http://www.w3.org/1999/html">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta
      name="viewport"
      content="user-scalable=no, initial-scale=1, maximum-scale=1, minimum-scale=1, width=device-width, height=device-height"
    />
    <link rel="stylesheet" href="./style/bundle.css" />
    <link rel="icon" href="./images/favicon.png" />
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/3.7.1/chart.min.js"></script>
    <link
      href="https://fonts.googleapis.com/css2?family=Nunito:ital,wght@0,400;0,600;0,700;1,400;1,600;1,700&display=swap"
      rel="stylesheet"
    />
    <link rel="stylesheet" href="//use.fontawesome.com/releases/v6.1.1/css/all.css" />
    <title>Дашборды</title>
  </head>
  <body>

    <header class="header">
      <div class="header__sidebar-part">
        <div class="header__toggle">
          <i class="fa-solid fa-bars fa-xl"></i>
        </div>
        <a href="/"><img class="header__logo" src="images/logo.svg" /></a>
      </div>

      <div class="header__main-part">
        <h3 class="header__page-title">Дашборды</h3>

        <div class="header__user-menu user-profile">
          <a href="/my-profile" class="user-profile__info" class="btn">
            <img src="./images/avatar.png" alt="" class="user-profile__avatar" />
            <span>User Name</span>
          </a>
          <a href="/logout.html" class="user-profile__logout btn">
            <i class="fa-solid fa-right-from-bracket fa-xl"></i>
          </a>
        </div>
      </div>
    </header>
```
-----

_Описание_

```html
      <div class="header__sidebar-part">
        <div class="header__toggle">
          <i class="fa-solid fa-bars fa-xl"></i>
        </div>
        <a href="/"><img class="header__logo" src="images/logo.svg" /></a>
      </div>
```
Логотип и переключалка сайдбара


------


```html
<title>Дашборды</title>
***
<h3 class="header__page-title">Дашборды</h3>
```
Название страницы

------


```
<a href="/my-profile"
```
Ссылка на мой профиль

------

```
<a href="/logout.html"
```
Ссылка на логаут
