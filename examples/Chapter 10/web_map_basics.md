---
theme: default
title: "Карта в браузере: Django, веб-сервис и OpenLayers"
info: |
  Разбор примеров Chapter 10 книги «Python Geospatial Development».
  Django, CGI-веб-сервис, OpenLayers — простыми словами.
layout: cover
class: text-center
transition: slide-left
mdc: true
---

# 🌐 Карта в браузере

## Django, веб-сервис и OpenLayers

<div class="mt-10 text-xl opacity-80">
Глава 10 · сервер · HTTP · карта в браузере
</div>

<div class="mt-10 text-sm opacity-60">
Понятно и без подготовки — даже если тебе 8 лет
</div>

<!--
Задача: показать три разных кирпичика веб-ГИС.
Django — сайт на сервере, веб-сервис — функция по HTTP,
OpenLayers — карта в браузере.
-->

---
layout: center
class: text-center
---

# Три кирпичика

<div class="mt-6 text-lg">
В главе 10 — три <b>отдельных</b> маленьких проекта.
</div>

<div class="mt-8 grid grid-cols-3 gap-5 text-left text-sm">

<div class="p-5 rounded-2xl bg-blue-50">
<div class="text-4xl">🐍</div>
<b>Django</b><br/>
Сайт-счётчик.<br/>
Сервер запоминает число.
</div>

<div class="p-5 rounded-2xl bg-green-50">
<div class="text-4xl">📏</div>
<b>Веб-сервис</b><br/>
Считает расстояние<br/>
по HTTP-запросу.
</div>

<div class="p-5 rounded-2xl bg-amber-50">
<div class="text-4xl">🗺️</div>
<b>OpenLayers</b><br/>
Карта из плиток<br/>
прямо в браузере.
</div>

</div>

<div class="mt-8 text-lg">
Они не связаны между собой. Это <b>три идеи</b>, из которых потом соберут большое приложение.
</div>

<!--
Важно: не один конвейер, а три независимых примера.
-->

---

# Как говорит браузер

<div class="mt-4 grid grid-cols-2 gap-6 items-center text-sm">

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
<b>Браузер</b> — клиент.<br/>
Он просит страницу.
</div>

<div class="p-3 rounded-xl bg-green-50">
<b>Сервер</b> — отвечает.<br/>
Он присылает HTML, текст<br/>
или картинку.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b>HTTP</b> — язык разговора.
</div>

</div>

<div class="text-center">

<svg viewBox="0 0 320 220" class="w-full">
  <rect x="10" y="20" width="100" height="60" rx="10" fill="#e3f2fd"
        stroke="#1565c0" stroke-width="2"/>
  <text x="60" y="55" text-anchor="middle" style="font-size:13px">🌐 браузер</text>
  <rect x="210" y="20" width="100" height="60" rx="10" fill="#e8f5e9"
        stroke="#2e7d32" stroke-width="2"/>
  <text x="260" y="55" text-anchor="middle" style="font-size:13px">🖥️ сервер</text>
  <path d="M110 40 H210" stroke="#555" stroke-width="2"/>
  <text x="160" y="32" text-anchor="middle" style="font-size:10px" fill="#555">запрос</text>
  <path d="M210 70 H110" stroke="#555" stroke-width="2"/>
  <text x="160" y="90" text-anchor="middle" style="font-size:10px" fill="#555">ответ</text>
  <rect x="10" y="125" width="300" height="80" rx="10" fill="#fff8e1"
        stroke="#ef6c00" stroke-width="2"/>
  <text x="160" y="150" text-anchor="middle" style="font-size:11px">GET /</text>
  <text x="160" y="170" text-anchor="middle" style="font-size:10px" fill="#555">URL + параметры</text>
  <text x="160" y="190" text-anchor="middle" style="font-size:10px" fill="#555">ответ: заголовки + тело</text>
</svg>

</div>

</div>

<div class="mt-2 p-3 rounded-xl bg-gray-50 text-sm">
<b>Content-Type</b> говорит, что внутри: <code>text/html</code>,
<code>text/plain</code> или <code>image/png</code>.
</div>

<!--
Как письмо: запрос — заказ, ответ — посылка с ярлыком.
-->

---

# Три роли

| Кто | Что делает | Пример из главы 10 |
| --- | --- | --- |
| Серверный фреймворк | собирает сайт | Django-счётчик |
| Веб-сервис | отвечает на запрос | расстояние по координатам |
| Клиентская карта | показывает карту | OpenLayers + OSM |

<div class="mt-5 p-4 rounded-xl bg-gray-50 text-sm">
<b>Фреймворк</b> — это набор готовых деталей для сайта.
Не язык и не библиотека для карт.
</div>

<!--
Три роли — три разных инструмента. Их можно комбинировать позже.
-->

---
layout: section
---

# 🐍 Часть 1. Django

## Сайт-счётчик: сервер запоминает число

---

# Что такое Django?

<div class="mt-5 grid grid-cols-2 gap-6 text-sm">

<div class="p-5 rounded-xl bg-blue-50">
<div class="text-3xl">🧱</div>
<b>Конструктор сайтов</b><br/>
Даёт готовые детали:<br/>
URL, база, шаблоны, сервер.
</div>

<div class="p-5 rounded-xl bg-green-50">
<div class="text-3xl">🐍</div>
<b>Python-фреймворк</b><br/>
Пишешь на Python,<br/>
а не на отдельном языке.
</div>

</div>

<div class="mt-6 text-lg">
Без Django пришлось бы вручную разбирать HTTP,<br/>
искать файлы и собирать HTML.
</div>

<div class="mt-3 p-4 rounded-xl bg-amber-50 text-sm">
<b>В книге Django 1.8.5</b> — старая версия. Современный Django
устроен иначе; код из книги не запустится «как есть».
</div>

<!--
Не пугать: идеи те же, меняются детали API.
-->

---

# Проект и приложение

<div class="mt-4 grid grid-cols-2 gap-6 text-sm">

<div class="p-5 rounded-xl bg-blue-50">
<div class="text-3xl">🏠</div>
<b>Проект</b><br/>
Весь сайт целиком.<br/>
Настройки, URL, запуск.
</div>

<div class="p-5 rounded-xl bg-green-50">
<div class="text-3xl">🚪</div>
<b>Приложение</b><br/>
Одна комната в доме:<br/>
свои модели, views, шаблоны.
</div>

</div>

<div class="mt-5 p-4 rounded-xl bg-gray-50 text-sm">

```
example/
  manage.py
  example/      ← проект: settings, urls, wsgi
  hello/        ← приложение: models, views, templates
```

</div>

<div class="mt-3 text-sm">
Проект — <b>дом</b>. Приложение — <b>комната</b>. В доме может быть много комнат.
</div>

<!--
В книге один проект example и одно приложение hello.
-->

---

# manage.py — пульт управления

<div class="mt-4 grid grid-cols-2 gap-6 text-sm">

<div>

```bash
python3 manage.py migrate
python3 manage.py runserver
```

</div>

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
<b><code>migrate</code></b><br/>
Создаёт таблицы в базе.
</div>

<div class="p-3 rounded-xl bg-green-50">
<b><code>runserver</code></b><br/>
Запускает учебный сервер<br/>
на <code>127.0.0.1:8000</code>.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b>Не для продакшна</b><br/>
Это простой сервер для разработки.
</div>

</div>

</div>

<div class="mt-3 p-3 rounded-xl bg-gray-50 text-sm">
Внутри <code>manage.py</code> ставит переменную
<code>DJANGO_SETTINGS_MODULE=example.settings</code>
и передаёт команду Django.
</div>

<!--
manage.py — как пульт: одна кнопка запускает нужную команду.
-->

---

# settings.py — инструкция

<div class="mt-3 grid grid-cols-2 gap-6 text-sm">

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
<b><code>INSTALLED_APPS</code></b><br/>
Какие приложения включены.<br/>
Здесь есть <code>hello</code>.
</div>

<div class="p-3 rounded-xl bg-green-50">
<b><code>ROOT_URLCONF</code></b><br/>
Где лежат маршруты:<br/>
<code>example.urls</code>.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b><code>TEMPLATES</code></b><br/>
Где искать HTML-шаблоны.
</div>

</div>

<div class="space-y-2">

<div class="p-3 rounded-xl bg-purple-50">
<b><code>DATABASES</code></b><br/>
SQLite-файл <code>db.sqlite3</code>.
</div>

<div class="p-3 rounded-xl bg-pink-50">
<b><code>DEBUG = True</code></b><br/>
Показывать ошибки подробно.
</div>

<div class="p-3 rounded-xl bg-red-50">
<b><code>SECRET_KEY</code></b><br/>
Секретный ключ. В книге<br/>
лежит прямо в файле — только для учёбы.
</div>

</div>

</div>

<div class="mt-3 text-sm">
В книге база — <b>SQLite</b>: один файл, без отдельного сервера.
</div>

<!--
settings.py — инструкция к дому: какие комнаты, где база, где шаблоны.
-->

---

# urls.py — коммутатор

<div class="mt-4 grid grid-cols-2 gap-6 text-sm">

<div>

```python
from django.conf.urls import url
from hello import views

urlpatterns = [
    url('^$', views.say_hello)
]
```

</div>

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
<b>URL → view</b><br/>
Пустой путь <code>/</code><br/>
идёт в <code>say_hello</code>.
</div>

<div class="p-3 rounded-xl bg-green-50">
<b>Один маршрут</b><br/>
В примере всего одна страница.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b><code>url()</code></b> — старый API.<br/>
В новом Django — <code>path()</code>.
</div>

</div>

</div>

<div class="mt-3 text-sm">
Коммутатор: какой адрес — такой обработчик.
</div>

<!--
URL — как номер комнаты, view — кто в ней живёт.
-->

---

# models.py — склад

<div class="mt-4 grid grid-cols-2 gap-6 text-sm">

<div>

```python
from django.db import models

class Counter(models.Model):
    count = models.IntegerField()
```

</div>

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
<b><code>Counter</code></b> — таблица<br/>
с одним числом.
</div>

<div class="p-3 rounded-xl bg-green-50">
<b><code>IntegerField</code></b> —<br/>
целое число.
</div>

<div class="p-3 rounded-xl bg-amber-50">
Django сам добавит<br/>
<code>id</code> — уникальный номер строки.
</div>

</div>

</div>

<div class="mt-3 p-4 rounded-xl bg-gray-50 text-sm">
Модель — это <b>описание таблицы</b> на Python.
Из неё Django делает SQL и таблицу в базе.
</div>

<!--
Модель — чертёж склада, а не сами данные.
-->

---

# views.py — мозг

<div class="mt-3 grid grid-cols-2 gap-6 text-sm">

<div>

```python
def say_hello(request):
    counter = Counter.objects.first()
    if counter == None:
        counter = Counter(count=0)

    counter.count = counter.count + 1
    counter.save()

    return render(request, "say_hello.html",
                  {"count": counter.count})
```

</div>

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
<b>1.</b> Взять первую строку<br/>
из таблицы.
</div>

<div class="p-3 rounded-xl bg-green-50">
<b>2.</b> Если строки нет —<br/>
создать счётчик с нулём.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b>3.</b> Прибавить 1<br/>
и сохранить.
</div>

<div class="p-3 rounded-xl bg-purple-50">
<b>4.</b> Отдать HTML<br/>
с числом.
</div>

</div>

</div>

<div class="mt-2 text-sm">
Первый запрос: 0 → 1. Второй: 1 → 2. Каждое обновление страницы увеличивает число.
</div>

<!--
View — это рецепт: прочитать, изменить, сохранить, показать.
-->

---

# template — лицо

<div class="mt-4 grid grid-cols-2 gap-6 text-sm">

<div>

```html
<html>
  <head><title>Hello</title></head>
  <body>
    Hello Number {{ count }}.
  </body>
</html>
```

</div>

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
<b><code>&#123;&#123; count &#125;&#125;</code></b> —<br/>
место для числа.
</div>

<div class="p-3 rounded-xl bg-green-50">
Django подставляет значение<br/>
из <code>render(..., {"count": ...})</code>.
</div>

<div class="p-3 rounded-xl bg-amber-50">
В браузере получится:<br/>
<code>Hello Number 1.</code>
</div>

</div>

</div>

<div class="mt-3 text-sm">
Шаблон — это <b>рыба</b> страницы. Django заполняет пустые места.
</div>

<!--
<code>&#123;&#123; &#125;&#125;</code> — как пропуск в тексте: «сюда вставь число».
-->

---

# migration — построить таблицу

<div class="mt-4 grid grid-cols-2 gap-6 text-sm">

<div>

```python
migrations.CreateModel(
    name='Counter',
    fields=[
        ('id', models.AutoField(...)),
        ('count', models.IntegerField()),
    ],
)
```

</div>

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
<b>Миграция</b> — инструкция,<br/>
как создать таблицу.
</div>

<div class="p-3 rounded-xl bg-green-50">
Файл уже лежит в<br/>
<code>hello/migrations/</code>.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<code>python3 manage.py migrate</code><br/>
применяет её и создаёт <code>db.sqlite3</code>.
</div>

</div>

</div>

<div class="mt-3 p-4 rounded-xl bg-gray-50 text-sm">
Без миграции таблицы нет — и первый запрос упадёт с ошибкой.
</div>

<!--
Миграция — как инструкция по сборке мебели: без неё детали не станут столом.
-->

---

# Путь одного запроса

<div class="mt-4 text-center text-sm">

<svg viewBox="0 0 620 200" class="w-full">
  <rect x="10" y="60" width="100" height="60" rx="10" fill="#e3f2fd"
        stroke="#1565c0" stroke-width="2"/>
  <text x="60" y="95" text-anchor="middle" style="font-size:12px">🌐 браузер</text>
  <path d="M110 90 H150" stroke="#555" stroke-width="2"/>
  <rect x="150" y="60" width="90" height="60" rx="10" fill="#fff8e1"
        stroke="#ef6c00" stroke-width="2"/>
  <text x="195" y="88" text-anchor="middle" style="font-size:11px">urls.py</text>
  <text x="195" y="105" text-anchor="middle" style="font-size:9px" fill="#555">маршрут</text>
  <path d="M240 90 H280" stroke="#555" stroke-width="2"/>
  <rect x="280" y="60" width="100" height="60" rx="10" fill="#e8f5e9"
        stroke="#2e7d32" stroke-width="2"/>
  <text x="330" y="88" text-anchor="middle" style="font-size:11px">views.py</text>
  <text x="330" y="105" text-anchor="middle" style="font-size:9px" fill="#555">логика</text>
  <path d="M380 90 H420" stroke="#555" stroke-width="2"/>
  <rect x="420" y="60" width="100" height="60" rx="10" fill="#f3e5f5"
        stroke="#6a1b9a" stroke-width="2"/>
  <text x="470" y="88" text-anchor="middle" style="font-size:11px">Counter</text>
  <text x="470" y="105" text-anchor="middle" style="font-size:9px" fill="#555">база</text>
  <path d="M470 120 V150 H330 V120" stroke="#6a1b9a" stroke-width="2" fill="none"/>
  <text x="400" y="168" text-anchor="middle" style="font-size:9px" fill="#6a1b9a">шаблон + число</text>
</svg>

</div>

<div class="mt-2 grid grid-cols-4 gap-2 text-center text-xs">
<div class="p-2 rounded bg-blue-50">1. Запрос <code>/</code></div>
<div class="p-2 rounded bg-green-50">2. Выбрать view</div>
<div class="p-2 rounded bg-amber-50">3. Изменить счётчик</div>
<div class="p-2 rounded bg-purple-50">4. Вернуть HTML</div>
</div>

<div class="mt-3 text-sm">
Первый раз: <b>0 → 1</b>. Потом: <b>1 → 2</b>, <b>2 → 3</b>…
</div>

<!--
Счётчик живёт в базе, а не в памяти браузера. Поэтому он общий для всех.
-->

---

# Запуск Django

<div class="mt-4 grid grid-cols-2 gap-6 text-sm">

<div>

```bash
cd "Chapter 10/Windows/Django Example/example"
python3 manage.py migrate
python3 manage.py runserver
```

</div>

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
Открой <code>http://127.0.0.1:8000/</code>.
</div>

<div class="p-3 rounded-xl bg-green-50">
Первый раз — <b>Hello Number 1</b>.<br/>
Обнови страницу — <b>2</b>.
</div>

<div class="p-3 rounded-xl bg-amber-50">
Рядом появится <code>db.sqlite3</code> —<br/>
это файл базы.
</div>

<div class="p-3 rounded-xl bg-red-50">
<b>Django здесь не установлен.</b><br/>
Код из книги старый; запуск<br/>
потребует установки и правок.
</div>

</div>

</div>

<!--
Не обещать запуск «из коробки». В архиве нет Django.
-->

---

# Ловушки Django

<div class="mt-2 grid grid-cols-2 gap-3 text-xs">

<div class="p-3 rounded-xl bg-red-50">
<b>1. Django 1.8.5</b><br/>
Очень старая версия.<br/>
Современный Django не совместим.
</div>

<div class="p-3 rounded-xl bg-red-50">
<b>2. <code>MIDDLEWARE_CLASSES</code></b><br/>
В новом Django — <code>MIDDLEWARE</code>.
</div>

<div class="p-3 rounded-xl bg-red-50">
<b>3. <code>url()</code> и <code>include(admin.site.urls)</code></b><br/>
Устаревший API маршрутов.
</div>

<div class="p-3 rounded-xl bg-red-50">
<b>4. <code>SECRET_KEY</code> в файле</b><br/>
Только для учебного примера.<br/>
Не выкладывай в интернет.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b>5. <code>DEBUG = True</code></b><br/>
Подробные ошибки — удобно<br/>
для учёбы, опасно для продакшна.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b>6. <code>ALLOWED_HOSTS = []</code></b><br/>
Для разработки; в продакшне<br/>
нужно указать домены.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b>7. Нет тестов</b><br/>
<code>hello/tests.py</code> пустой.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b>8. Порт 8000</b><br/>
Совпадает с веб-сервисом<br/>
из этой же главы.
</div>

</div>

<div class="mt-2 text-xs opacity-70">
Это учебный код из книги, а не готовый сайт.
</div>

<!--
Не «чинить» всё сразу. Сначала понять, что именно мешает запуску.
-->

---
layout: section
---

# 📏 Часть 2. Веб-сервис

## Калькулятор расстояний по HTTP

---

# Что такое веб-сервис?

<div class="mt-5 grid grid-cols-2 gap-6 text-sm">

<div class="p-5 rounded-xl bg-blue-50">
<div class="text-3xl">📨</div>
<b>Запрос</b><br/>
Числа: широта и долгота<br/>
двух точек.
</div>

<div class="p-5 rounded-xl bg-green-50">
<div class="text-3xl">📏</div>
<b>Ответ</b><br/>
Одно число — расстояние<br/>
в метрах.
</div>

</div>

<div class="mt-6 text-lg">
Это как <b>калькулятор</b>, который живёт на сервере<br/>
и отвечает не картинкой, а текстом.
</div>

<div class="mt-3 p-4 rounded-xl bg-amber-50 text-sm">
Клиентом может быть Python, браузер, телефон<br/>
или другой сервер — язык не важен.
</div>

<!--
Веб-сервис — функция, доступная по URL.
-->

---

# greatCircleDistance.py

<div class="mt-3 grid grid-cols-2 gap-6 text-sm">

<div>

```python
form = cgi.FieldStorage()

lat1 = float(form['lat1'].value)
long1 = float(form['long1'].value)
lat2 = float(form['lat2'].value)
long2 = float(form['long2'].value)

geod = pyproj.Geod(ellps="WGS84")
angle1, angle2, distance = geod.inv(
    long1, lat1, long2, lat2)

print('Content-Type: text/plain')
print()
print("{:.4f}".format(distance))
```

</div>

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
<b><code>cgi.FieldStorage</code></b><br/>
читает параметры запроса.
</div>

<div class="p-3 rounded-xl bg-green-50">
<b><code>geod.inv</code></b><br/>
две точки → расстояние<br/>
по шарику Земли.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b><code>text/plain</code></b><br/>
ответ — просто текст,<br/>
а не HTML-страница.
</div>

<div class="p-3 rounded-xl bg-gray-50">
Пустая строка после заголовка<br/>
отделяет заголовки от тела.
</div>

</div>

</div>

<!--
Порядок: заголовок, пустая строка, тело. Без пустой строки браузер не поймёт.
-->

---

# Что вернёт сервис

<div class="mt-6 text-center">

<div class="text-6xl font-mono">49194.4632</div>

<div class="mt-3 text-xl">
метра
</div>

<div class="mt-3 text-lg opacity-70">
≈ <b>49,2 км</b> между Манчестером и Ливерпулем
</div>

</div>

<div class="mt-6 grid grid-cols-2 gap-4 text-sm">

<div class="p-4 rounded-xl bg-blue-50">
<b>Манчестер:</b><br/>
<code>53.478948, -2.246017</code>
</div>

<div class="p-4 rounded-xl bg-green-50">
<b>Ливерпуль:</b><br/>
<code>53.411142, -2.977638</code>
</div>

</div>

<div class="mt-3 p-3 rounded-xl bg-gray-50 text-sm">
Это настоящее число: его считает <code>pyproj.Geod</code> по тем же координатам.
</div>

<!--
Не «примерно 50 км», а точный ответ сервиса с четырьмя знаками.
-->

---

# callWebService.py

<div class="mt-3 grid grid-cols-2 gap-6 text-sm">

<div>

```python
import urllib

URL = ("http://127.0.0.1:8000/"
       "cgi-bin/greatCircleDistance.py")

params = urllib.urlencode({
    'lat1': 53.478948,
    'long1': -2.246017,
    'lat2': 53.411142,
    'long2': -2.977638})

f = urllib.urlopen(URL, params)
response = f.read()
f.close()

print(response)
```

</div>

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
<b>Клиент</b> отправляет параметры<br/>
на сервер.
</div>

<div class="p-3 rounded-xl bg-green-50">
<b><code>urlencode</code></b> собирает<br/>
строку запроса.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b><code>urlopen</code></b> делает запрос<br/>
и читает ответ.
</div>

<div class="p-3 rounded-xl bg-red-50">
<b>Это Python 2!</b><br/>
В Python 3 такого <code>urllib</code> нет.
</div>

</div>

</div>

<div class="mt-2 text-sm">
В книге клиент и сервер — две программы на одном компьютере.
</div>

<!--
Клиент — как заказчик, сервер — как калькулятор за стойкой.
-->

---

# Python 2 → Python 3

<div class="mt-3 grid grid-cols-2 gap-6 text-sm">

<div>

```python
# Python 3
import urllib.parse
import urllib.request

URL = ("http://127.0.0.1:8000/"
       "cgi-bin/greatCircleDistance.py")

data = urllib.parse.urlencode({
    'lat1': 53.478948,
    'long1': -2.246017,
    'lat2': 53.411142,
    'long2': -2.977638}).encode()

with urllib.request.urlopen(URL, data) as f:
    print(f.read().decode())
```

</div>

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
<b><code>urllib.parse</code></b> —<br/>
кодирование параметров.
</div>

<div class="p-3 rounded-xl bg-green-50">
<b><code>urllib.request</code></b> —<br/>
сам запрос.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b><code>.encode()</code></b><br/>
строка → байты.
</div>

<div class="p-3 rounded-xl bg-purple-50">
<b><code>.decode()</code></b><br/>
ответ → текст.
</div>

</div>

</div>

<div class="mt-2 text-sm">
Логика та же: собрать параметры, отправить, прочитать ответ.
</div>

<!--
Это не «переписывание книги», а перевод старого клиента на современный Python.
-->

---

# webserver.py — официант

<div class="mt-3 grid grid-cols-2 gap-6 text-sm">

<div>

```python
import http.server

address = ('', 8000)
handler = http.server.CGIHTTPRequestHandler
server = http.server.HTTPServer(address, handler)
server.serve_forever()
```

</div>

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
<b><code>CGIHTTPRequestHandler</code></b><br/>
запускает скрипты из <code>cgi-bin/</code>.
</div>

<div class="p-3 rounded-xl bg-green-50">
<b>Порт 8000</b><br/>
Тот же адрес, что в клиенте.
</div>

<div class="p-3 rounded-xl bg-amber-50">
Запускать из папки<br/>
<code>Example Web Service</code>.
</div>

<div class="p-3 rounded-xl bg-red-50">
<b>Не для интернета.</b><br/>
Это учебный локальный сервер.
</div>

</div>

</div>

<div class="mt-2 text-sm">
Один сервер — один сервис. Не запускай одновременно с Django на том же порту.
</div>

<!--
Порт 8000 занят Django? Значит, второй сервер не стартует.
-->

---

# Проверка через curl

<div class="mt-4 grid grid-cols-2 gap-6 text-sm">

<div>

```bash
curl -s -X POST \
  -d "lat1=53.478948&long1=-2.246017" \
  -d "lat2=53.411142&long2=-2.977638" \
  http://127.0.0.1:8000/cgi-bin/greatCircleDistance.py
```

</div>

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
<b><code>curl</code></b> — клиент<br/>
прямо из терминала.
</div>

<div class="p-3 rounded-xl bg-green-50">
Ответ:<br/>
<code>49194.4632</code>
</div>

<div class="p-3 rounded-xl bg-amber-50">
Так можно проверить сервис<br/>
без Python 2.
</div>

</div>

</div>

<div class="mt-3 p-3 rounded-xl bg-gray-50 text-sm">
Если ответ пустой или ошибка 500 — смотри shebang, порт и наличие
<code>cgi-bin/greatCircleDistance.py</code>.
</div>

<!--
curl — удобная «рука» для HTTP-запроса.
-->

---

# Ловушки веб-сервиса

<div class="mt-2 grid grid-cols-2 gap-3 text-xs">

<div class="p-3 rounded-xl bg-red-50">
<b>1. Shebang</b><br/>
<code>#!/usr/local/bin/python3</code><br/>
здесь такого пути нет.
</div>

<div class="p-3 rounded-xl bg-red-50">
<b>2. Клиент Python 2</b><br/>
<code>urllib.urlencode</code><br/>
не работает в Python 3.
</div>

<div class="p-3 rounded-xl bg-red-50">
<b>3. Порт 8000 занят</b><br/>
Django или другой сервер<br/>
может уже слушать его.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b>4. Нет авторизации</b><br/>
Любой, кто дотянется,<br/>
может вызвать сервис.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b>5. Только локально</b><br/>
<code>127.0.0.1</code> — это<br/>
твой компьютер.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b>6. <code>pyproj</code></b><br/>
Нужен установленный пакет;<br/>
в книге старая версия API.
</div>

</div>

<div class="mt-2 text-xs opacity-70">
Сервис возвращает текст, а не HTML. Это нормально для API.
</div>

<!--
Не путать «страницу» и «API»: у них разный Content-Type и назначение.
-->

---
layout: section
---

# 🗺️ Часть 3. OpenLayers

## Карта из плиток в браузере

---

# Карта из плиток

<div class="mt-4 grid grid-cols-2 gap-6 items-center text-sm">

<div>

<div class="p-3 rounded-xl bg-blue-50 mb-2">
Карта — не одна большая картинка,<br/>
а <b>мозаика</b> из маленьких плиток.
</div>

<div class="p-3 rounded-xl bg-green-50 mb-2">
Браузер запрашивает только те плитки,<br/>
которые видны на экране.
</div>

<div class="p-3 rounded-xl bg-amber-50">
Плитки приходят с сервера<br/>
OpenStreetMap.
</div>

</div>

<div class="text-center">

<svg viewBox="0 0 300 220" class="w-full">
  <rect x="10" y="20" width="280" height="160" fill="#e3f2fd"
        stroke="#1565c0" stroke-width="2"/>
  <g stroke="#90caf9" stroke-width="1">
    <path d="M50 20V180M90 20V180M130 20V180M170 20V180M210 20V180M250 20V180"/>
    <path d="M10 60H290M10 100H290M10 140H290"/>
  </g>
  <rect x="130" y="60" width="40" height="40" fill="#ffd54f"
        stroke="#ef6c00" stroke-width="2"/>
  <rect x="170" y="60" width="40" height="40" fill="#a5d6a7"
        stroke="#2e7d32" stroke-width="2"/>
  <rect x="130" y="100" width="40" height="40" fill="#a5d6a7"
        stroke="#2e7d32" stroke-width="2"/>
  <text x="150" y="200" text-anchor="middle" style="font-size:11px" fill="#0d47a1">каждая клетка — отдельная картинка</text>
</svg>

</div>

</div>

<div class="mt-2 text-sm">
Можно двигать и приближать: браузер подгружает новые плитки.
</div>

<!--
Мозаика: как пазл, который собирается на экране.
-->

---

# OpenLayers Example.html

<div class="mt-3 grid grid-cols-2 gap-6 text-sm">

<div>

```javascript
var source = new ol.source.OSM();
var layer = new ol.layer.Tile({source: source});

var origin = ol.proj.fromLonLat([0, 0]);
var view = new ol.View({center: origin, zoom: 1});

var map = new ol.Map({
  target: "map",
  layers: [layer],
  view: view
});
```

</div>

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
<b><code>ol.source.OSM</code></b><br/>
источник плиток OpenStreetMap.
</div>

<div class="p-3 rounded-xl bg-green-50">
<b><code>ol.layer.Tile</code></b><br/>
слой, который рисует плитки.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b><code>ol.View</code></b><br/>
центр и масштаб.
</div>

<div class="p-3 rounded-xl bg-purple-50">
<b><code>ol.Map</code></b><br/>
собирает всё в <code>&lt;div id="map"&gt;</code>.
</div>

</div>

</div>

<div class="mt-2 text-sm">
HTML-страница подключает OpenLayers с внешнего сайта, а потом вызывает
<code>initMap()</code> при загрузке.
</div>

<!--
Четыре детали: источник, слой, вид, карта.
-->

---

# fromLonLat: координаты для карты

<div class="mt-4 grid grid-cols-2 gap-6 text-sm">

<div>

```javascript
var origin = ol.proj.fromLonLat([0, 0]);
var view = new ol.View({
  center: origin,
  zoom: 1
});
```

</div>

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
<b><code>[0, 0]</code></b> —<br/>
долгота 0, широта 0.
</div>

<div class="p-3 rounded-xl bg-green-50">
Это точка в Атлантике,<br/>
у берегов Африки.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b><code>fromLonLat</code></b><br/>
переводит градусы в проекцию<br/>
карты (Web Mercator).
</div>

<div class="p-3 rounded-xl bg-purple-50">
<b><code>zoom: 1</code></b><br/>
показывает почти весь мир.
</div>

</div>

</div>

<div class="mt-3 p-3 rounded-xl bg-gray-50 text-sm">
Порядок в <code>[0, 0]</code> — <b>долгота, широта</b>, как в
<code>ST_MakePoint</code> из прошлых глав.
</div>

<!--
Та же ловушка: сначала долгота, потом широта.
-->

---

# Что видно в браузере

<div class="mt-5 grid grid-cols-3 gap-4 text-sm text-left">

<div class="p-4 rounded-xl bg-blue-50">
<div class="text-3xl">🌍</div>
<b>Мир</b><br/>
Карта почти целиком.
</div>

<div class="p-4 rounded-xl bg-green-50">
<div class="text-3xl">🖱️</div>
<b>Можно двигать</b><br/>
OpenLayers сам подгружает плитки.
</div>

<div class="p-4 rounded-xl bg-amber-50">
<div class="text-3xl">📍</div>
<b>Но меток нет</b><br/>
Пример показывает только фон.
</div>

</div>

<div class="mt-6 text-lg">
Это <b>клиентская</b> карта: она живёт в браузере,<br/>
а не рисуется на сервере, как Mapnik.
</div>

<div class="mt-3 p-4 rounded-xl bg-gray-50 text-sm">
Mapnik делает один PNG. OpenLayers собирает карту из многих плиток и умеет
двигать/масштабировать без перезагрузки страницы.
</div>

<!--
Разница: серверная картинка vs интерактивная клиентская карта.
-->

---

# Ловушки OpenLayers

<div class="mt-2 grid grid-cols-2 gap-3 text-xs">

<div class="p-3 rounded-xl bg-red-50">
<b>1. Версия 3.10.1</b><br/>
Очень старая; современный API<br/>
совсем другой.
</div>

<div class="p-3 rounded-xl bg-red-50">
<b>2. Внешний CDN</b><br/>
<code>openlayers.org</code> может<br/>
не открыться / вернуть 403.
</div>

<div class="p-3 rounded-xl bg-red-50">
<b>3. Нужен интернет</b><br/>
Без сети плитки OSM<br/>
не загрузятся.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b>4. <code>http://</code> в ссылках</b><br/>
На HTTPS-странице браузер<br/>
может заблокировать.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b>5. Нет меток</b><br/>
Только фон; маркеры<br/>
надо добавлять отдельно.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b>6. Нет attribution</b><br/>
У OSM есть правила<br/>
указания авторства.
</div>

</div>

<div class="mt-2 text-xs opacity-70">
Пример учебный: показывает идею, а не готовую карту для сайта.
</div>

<!--
Не «сломался браузер»: скорее всего, старый CDN или нет интернета.
-->

---
layout: section
---

# 🧰 Часть 4. Собираем

## Три кирпичика и порядок запуска

---

# Три кирпичика вместе

<div class="mt-4 grid grid-cols-3 gap-4 text-sm text-left">

<div class="p-4 rounded-xl bg-blue-50">
<div class="text-3xl">🐍</div>
<b>Django</b><br/>
Серверный сайт.<br/>
URL, views, модели, шаблоны.
</div>

<div class="p-4 rounded-xl bg-green-50">
<div class="text-3xl">📏</div>
<b>Веб-сервис</b><br/>
Функция по HTTP.<br/>
Запрос → текст.
</div>

<div class="p-4 rounded-xl bg-amber-50">
<div class="text-3xl">🗺️</div>
<b>OpenLayers</b><br/>
Карта в браузере.<br/>
Плитки, view, слои.
</div>

</div>

<div class="mt-6 text-lg">
В главах 11–12 эти идеи встретятся:<br/>
Django + PostGIS + Mapnik + OpenLayers = <b>ShapeEditor</b>.
</div>

<div class="mt-3 text-sm opacity-70">
Но в главе 10 они ещё не связаны. Это три отдельных упражнения.
</div>

<!--
Не создавать ложное впечатление, что глава 10 — одно приложение.
-->

---

# Порядок запуска

<div class="mt-3 grid grid-cols-2 gap-4 text-sm">

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
<b>Django-счётчик</b><br/>
<code>cd "Chapter 10/Windows/Django Example/example"</code><br/>
<code>python3 manage.py migrate</code><br/>
<code>python3 manage.py runserver</code>
</div>

<div class="p-3 rounded-xl bg-green-50">
<b>Веб-сервис</b><br/>
<code>cd "Chapter 10/Windows/Example Web Service"</code><br/>
<code>python3 webserver.py</code>
</div>

</div>

<div class="space-y-2">

<div class="p-3 rounded-xl bg-amber-50">
<b>OpenLayers</b><br/>
Открой <code>OpenLayers Example.html</code><br/>
в браузере. Нужен интернет.
</div>

<div class="p-3 rounded-xl bg-red-50">
<b>Не запускай Django и сервис<br/>
одновременно на порту 8000.</b>
</div>

<div class="p-3 rounded-xl bg-gray-50">
Django и OpenLayers здесь<br/>
не связаны: это разные примеры.
</div>

</div>

</div>

<!--
Три независимых запуска. Порядок между ними не важен.
-->

---

# Что запомнить

<div class="mt-5 grid grid-cols-2 gap-4 text-left text-sm">

<div class="p-4 rounded-xl bg-blue-50">🐍 <b>Django</b> — фреймворк для сайта на Python</div>
<div class="p-4 rounded-xl bg-green-50">🏠 <b>Проект</b> — дом, <b>приложение</b> — комната</div>
<div class="p-4 rounded-xl bg-amber-50">🔀 <b>URL → view</b> — коммутатор сайта</div>
<div class="p-4 rounded-xl bg-pink-50">🗄️ <b>Модель + миграция</b> — таблица в базе</div>
<div class="p-4 rounded-xl bg-purple-50">📏 <b>Веб-сервис</b> — функция, доступная по HTTP</div>
<div class="p-4 rounded-xl bg-teal-50">📄 <b>Content-Type</b> говорит, что в ответе</div>
<div class="p-4 rounded-xl bg-orange-50">🗺️ <b>OpenLayers</b> — карта из плиток в браузере</div>
<div class="p-4 rounded-xl bg-gray-100">🔄 <b>fromLonLat</b> — долгота, широта → проекция</div>

</div>

<div class="mt-8 text-xl">
Сайт, сервис и карта — три разных инструмента.
</div>

<!--
Финальная мысль: не путать сервер, API и клиентскую карту.
-->

---

# Проверь себя

<div class="mt-4 space-y-3 text-left text-base">

<div class="p-4 rounded-xl bg-blue-50">
<b>1.</b> Чем проект Django отличается от приложения?
</div>

<div class="p-4 rounded-xl bg-green-50">
<b>2.</b> Почему счётчик увеличивается при каждом обновлении страницы?
</div>

<div class="p-4 rounded-xl bg-amber-50">
<b>3.</b> Чем веб-сервис отличается от обычной HTML-страницы?
</div>

<div class="p-4 rounded-xl bg-purple-50">
<b>4.</b> Почему OpenLayers может двигать карту без перезагрузки страницы?
</div>

</div>

<div class="mt-4 text-sm opacity-60">
Ответы — на следующем слайде. Сначала попробуй сам 🙂
</div>

<!--
Дать 30 секунд. Можно отвечать хором.
-->

---

# Ответы

<div class="mt-3 space-y-3 text-left text-sm">

<div class="p-4 rounded-xl bg-blue-50">
<b>1.</b> Проект — весь сайт с настройками. Приложение — отдельная часть
с моделями, views и шаблонами. В книге проект <code>example</code>,
приложение <code>hello</code>.
</div>

<div class="p-4 rounded-xl bg-green-50">
<b>2.</b> View читает число из базы, прибавляет 1 и сохраняет.
База помнит значение между запросами.
</div>

<div class="p-4 rounded-xl bg-amber-50">
<b>3.</b> Веб-сервис отвечает <b>данными</b> (<code>text/plain</code>),
а страница — <b>HTML</b>. Сервис нужен программам, страница — людям.
</div>

<div class="p-4 rounded-xl bg-purple-50">
<b>4.</b> Карта собрана из плиток. При движении браузер запрашивает
новые плитки и перерисовывает сцену без перезагрузки.
</div>

</div>

<div class="mt-3 text-xs opacity-70">
Ещё вопрос: почему в <code>fromLonLat([0, 0])</code> сначала долгота?
Потому что это <code>[x, y]</code>, как в <code>ST_MakePoint</code>.
</div>

<!--
Если ответы не сошлись — вернуться к слайдам про Django и плитки.
-->

---

# Словарик

<div class="mt-3 grid grid-cols-2 gap-3 text-left text-xs">

<div class="p-3 rounded-xl bg-blue-50">
<b>HTTP</b><br/>
Язык запросов и ответов в вебе.
</div>

<div class="p-3 rounded-xl bg-green-50">
<b>Django</b><br/>
Python-фреймворк для сайтов.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b>Проект</b><br/>
Весь сайт целиком.
</div>

<div class="p-3 rounded-xl bg-purple-50">
<b>Приложение</b><br/>
Часть сайта со своей логикой.
</div>

<div class="p-3 rounded-xl bg-pink-50">
<b>View</b><br/>
Что сделать по запросу.
</div>

<div class="p-3 rounded-xl bg-orange-50">
<b>Модель</b><br/>
Описание таблицы в базе.
</div>

<div class="p-3 rounded-xl bg-teal-50">
<b>Миграция</b><br/>
Инструкция создать таблицу.
</div>

<div class="p-3 rounded-xl bg-gray-100">
<b>Шаблон</b><br/>
HTML с местами для данных.
</div>

<div class="p-3 rounded-xl bg-blue-50">
<b>CGI</b><br/>
Запуск скрипта по HTTP.
</div>

<div class="p-3 rounded-xl bg-green-50">
<b>Веб-сервис</b><br/>
Функция, доступная по URL.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b>Плитка</b><br/>
Маленькая картинка карты.
</div>

<div class="p-3 rounded-xl bg-purple-50">
<b>OpenLayers</b><br/>
Библиотека карт для браузера.
</div>

</div>

<!--
Словарик можно распечатать и держать перед глазами.
-->

---

# Попробуй сам

<div class="grid grid-cols-2 gap-6 mt-2 text-sm">

<div>

<div class="p-4 rounded-xl bg-blue-50 mb-3">
<b>1. Счётчик</b><br/>
Открой Django-страницу три раза.<br/>
Какие числа увидишь?
</div>

<div class="p-4 rounded-xl bg-green-50 mb-3">
<b>2. Расстояние</b><br/>
Поменяй координаты в клиенте<br/>
на Москву и Санкт-Петербург.<br/>
Что вернёт сервис?
</div>

<div class="p-4 rounded-xl bg-amber-50">
<b>3. Карта</b><br/>
Поменяй <code>[0, 0]</code> на координаты<br/>
своего города. Что окажется в центре?
</div>

</div>

<div>

<div class="p-4 rounded-xl bg-gray-50 mb-3">
<b>Ответы для самопроверки:</b><br/>
1) 1, 2, 3;<br/>
2) расстояние в метрах (около 634 км);<br/>
3) твой город в центре карты.
</div>

<div class="p-4 rounded-xl bg-red-50 mb-3">
<b>Осторожно:</b> Django, OpenLayers CDN<br/>
и данные в архиве могут не работать<br/>
без установки и интернета.
</div>

<div class="p-4 rounded-xl bg-blue-50">
<b>Но идею можно проверить на бумаге:</b><br/>
нарисуй запрос, ответ и плитку.
</div>

</div>

</div>

<!--
Ответ про Москву–Петербург: около 634 км по прямой; точное число зависит от координат.
-->

---

# Домашнее задание

<div class="mt-4 grid grid-cols-2 gap-4 text-left text-sm">

<div class="p-4 rounded-xl bg-blue-50">
<b>1. Дом и комната</b><br/>
Нарисуй проект и приложение.<br/>
Подпиши, где settings, urls, views.
</div>

<div class="p-4 rounded-xl bg-green-50">
<b>2. Запрос и ответ</b><br/>
Придумай свой веб-сервис:<br/>
что приходит, что возвращается?
</div>

<div class="p-4 rounded-xl bg-amber-50">
<b>3. Мозаика</b><br/>
Нарисуй карту из 9 плиток.<br/>
Какие видны при zoom 1?
</div>

<div class="p-4 rounded-xl bg-purple-50">
<b>4. Три роли</b><br/>
Объясни, чем Django отличается<br/>
от OpenLayers.
</div>

</div>

<div class="mt-6 text-lg">
Главное: сайт, сервис и карта — <b>разные слои</b> одной будущей системы.
</div>

<!--
Задание 4 — главное: не путать серверную и клиентскую части.
-->

---
layout: center
class: text-center
---

# Карта в браузере

<div class="mt-6 text-xl">
Сайт на сервере.<br/>
Сервис по HTTP.<br/>
Карта из плиток.
</div>

<div class="mt-8 text-5xl">🐍 → 📏 → 🗺️</div>

<div class="mt-8 text-sm opacity-60">
По материалам главы 10 книги «Python Geospatial Development», 3-е издание.<br/>
Django 1.8, OpenLayers 3.10.1 и Python 2-клиент — старые версии;<br/>
Django в архиве нет, а внешний CDN может быть недоступен.
</div>

<div class="mt-5 text-sm opacity-40">
А теперь придумай свою страницу, сервис или слой карты. 🙂
</div>

<!--
Закрыть вопросом: что бы ты сделал сервером, а что — браузером?
-->
