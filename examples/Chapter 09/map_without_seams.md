---
theme: default
title: "Карта без швов: тайлы и 180-й меридиан"
info: |
  Разбор скриптов Chapter 09 книги «Python Geospatial Development».
  Тайлы, зум, линия перемены дат и ускорение DISTAL — простыми словами.
layout: cover
class: text-center
transition: slide-left
mdc: true
---

# 🌍 Карта без швов

## Как ускорить карту и починить 180-й меридиан

<div class="mt-10 text-xl opacity-80">
Глава 09 · тайлы · зум · линия перемены дат
</div>

<div class="mt-10 text-sm opacity-60">
Понятно и без подготовки — даже если тебе 8 лет
</div>

<!--
Задача: показать две проблемы главы 08 — скорость и разрыв на 180° —
и два решения: тайлы и сдвиг стран.
-->

---
layout: center
class: text-center
---

# Что уже было в главе 08

<div class="mt-6 text-lg">
DISTAL уже умеет: выбрать страну, ткнуть в карту<br/>
и найти места в радиусе 10 миль.
</div>

<div class="mt-8 grid grid-cols-2 gap-8 text-left text-base">

<div class="p-6 rounded-2xl bg-red-50">
<div class="text-4xl">🐢</div>
<b>Медленно</b><br/>
Каждый клик ищет по всей большой таблице берегов.
</div>

<div class="p-6 rounded-2xl bg-amber-50">
<div class="text-4xl">✂️</div>
<b>Криво на 180°</b><br/>
Страны на линии перемены дат рвутся на две части.
</div>

</div>

<div class="mt-8 text-lg">
Глава 09 чинит <b>обе</b> проблемы.
</div>

<!--
Сначала напомнить, что приложение уже работает.
Глава 09 — не «с нуля», а улучшение.
-->

---

# Две проблемы — два решения

<div class="mt-5 space-y-4 text-left text-base">

<div class="p-5 rounded-xl bg-blue-50">
<b>1. Скорость</b><br/>
Нарезаем берега на маленькие клетки — <b>тайлы</b>.<br/>
Клик смотрит только в одну клетку, а не во весь мир.
</div>

<div class="p-5 rounded-xl bg-amber-50">
<b>2. Шов на 180°</b><br/>
Сдвигаем части страны на 360°, чтобы они встретились<br/>
на одной стороне плоской карты.
</div>

<div class="p-5 rounded-xl bg-green-50">
<b>Бонус: лупа</b><br/>
<b>Shift + клик</b> приближает карту вокруг выбранной точки.
</div>

</div>

<div class="mt-5 text-sm opacity-70">
Три улучшения — три новых приёма в коде.
</div>

<!--
Не надо запоминать имена скриптов сразу. Сначала — три идеи.
-->

---

# Большая картина

<div class="mt-4 grid grid-cols-2 gap-6 text-sm">

<div class="space-y-2">

<div class="p-3 rounded-xl bg-green-50">
<b>Берега</b><br/>
<code>shorelines</code> (level 1)
</div>

<div class="text-center text-xl">↓</div>

<div class="p-3 rounded-xl bg-blue-50">
<b><code>tileShorelines.py</code></b><br/>
режет на клетки 1° × 1°
</div>

<div class="text-center text-xl">↓</div>

<div class="p-3 rounded-xl bg-amber-50">
<b><code>tiled_shorelines</code></b><br/>
64 800 тайлов с запасом 100 км
</div>

</div>

<div class="space-y-2">

<div class="p-3 rounded-xl bg-purple-50">
<b>Страны</b><br/>
<code>countries</code>
</div>

<div class="text-center text-xl">↓</div>

<div class="p-3 rounded-xl bg-pink-50">
<b><code>import_world_borders.py</code></b><br/>
сдвигает части на 360°
</div>

<div class="text-center text-xl">↓</div>

<div class="p-3 rounded-xl bg-gray-50">
<b>Клик</b><br/>
<code>selectArea.py</code> → <code>showResults.py</code>
</div>

</div>

</div>

<div class="mt-4 p-3 rounded-xl bg-gray-50 text-sm">
Mapnik рисует <b>один тайл</b> и звёздочки — быстро и без шва.
</div>

<!--
Две ветки: берега готовим заранее, страны чиним при импорте.
-->

---

# Почему было медленно?

<div class="mt-5 grid grid-cols-3 gap-4 text-left text-sm">

<div class="p-4 rounded-xl bg-red-50">
<div class="text-3xl">🗄️</div>
<b>Огромная таблица</b><br/>
В <code>shorelines</code> лежат<br/>
все уровни берегов.
</div>

<div class="p-4 rounded-xl bg-amber-50">
<div class="text-3xl">🔎</div>
<b>Каждый клик</b><br/>
Mapnik ищет и рисует<br/>
много береговых фигур.
</div>

<div class="p-4 rounded-xl bg-blue-50">
<div class="text-3xl">🐌</div>
<b>Повтор</b><br/>
Одно и то же<br/>
при каждом запросе.
</div>

</div>

<div class="mt-6 text-lg">
Это как искать одну книгу, перебирая <b>всю библиотеку</b>.
</div>

<div class="mt-3 text-sm opacity-70">
Нужен каталог: маленькие ящики, в каждом — только свой кусочек.
</div>

<!--
Не утверждать точные секунды: мы не мерили.
Главное — принцип: меньше данных на каждый клик.
-->

---

# Идея: нарезать мир на клетки

<div class="mt-3 grid grid-cols-2 gap-6 items-center text-sm">

<div>

<div class="p-3 rounded-xl bg-blue-50 mb-2">
<b>1° широты × 1° долготы</b><br/>
Примерно 111 × 111 км у экватора.
</div>

<div class="p-3 rounded-xl bg-green-50 mb-2">
Каждая клетка — <b>тайл</b>.<br/>
В ней только местный берег.
</div>

<div class="p-3 rounded-xl bg-amber-50">
Клик ищет в <b>одной</b> клетке,<br/>
а не во всём мире.
</div>

</div>

<div class="text-center">

<svg viewBox="0 0 300 220" class="w-full">
  <rect x="10" y="20" width="280" height="150" fill="#e3f2fd"
        stroke="#1565c0" stroke-width="2"/>
  <g stroke="#90caf9" stroke-width="1">
    <path d="M30 20V170M50 20V170M70 20V170M90 20V170M110 20V170M130 20V170M150 20V170M170 20V170M190 20V170M210 20V170M230 20V170M250 20V170M270 20V170"/>
    <path d="M10 40H290M10 60H290M10 80H290M10 100H290M10 120H290M10 140H290M10 160H290"/>
  </g>
  <rect x="170" y="80" width="20" height="20" fill="#ffd54f"
        stroke="#ef6c00" stroke-width="2"/>
  <text x="150" y="195" text-anchor="middle" style="font-size:11px" fill="#0d47a1">мир — большая шоколадка</text>
  <text x="180" y="75" style="font-size:10px" fill="#e65100">один тайл</text>
</svg>

</div>

</div>

<div class="mt-2 text-sm">
Тайл — это <b>клетка на карте</b>, как один кусочек шоколадки.
</div>

<!--
Метафора шоколадки: целиком есть неудобно, по кусочку — проще.
-->

---

# Тайл с запасом

<div class="mt-3 grid grid-cols-2 gap-6 items-center text-sm">

<div>

<div class="p-3 rounded-xl bg-blue-50 mb-2">
<b>1°</b> — сама клетка.
</div>

<div class="p-3 rounded-xl bg-green-50 mb-2">
<b>100 км</b> — запас со всех сторон.<br/>
Он нужен, если точка клика<br/>
стоит у самого края клетки.
</div>

<div class="p-3 rounded-xl bg-amber-50">
Иначе берег «за краем»<br/>
не попадёт на карту.
</div>

</div>

<div class="text-center">

<svg viewBox="0 0 280 220" class="w-full">
  <rect x="10" y="20" width="260" height="180" fill="#e3f2fd"/>
  <rect x="70" y="65" width="120" height="90" fill="#fff8e1"
        stroke="#ef6c00" stroke-width="2" stroke-dasharray="7 4"/>
  <path d="M80 130 Q120 110 150 135 T195 125"
        fill="none" stroke="#2e7d32" stroke-width="4"/>
  <rect x="100" y="90" width="50" height="40" fill="none"
        stroke="#1565c0" stroke-width="2"/>
  <text x="125" y="84" text-anchor="middle" style="font-size:10px" fill="#0d47a1">1°</text>
  <text x="125" y="178" text-anchor="middle" style="font-size:10px" fill="#e65100">100 км запаса</text>
  <text x="30" y="35" style="font-size:11px" fill="#555">берег</text>
</svg>

</div>

</div>

<div class="mt-2 p-3 rounded-xl bg-gray-50 text-sm">
Такой тайл можно безопасно двигать: он всё равно «зацепит» берег рядом с кликом.
</div>

<!--
Запас — как поля у наклейки: картинка не обрезается по самому краю.
-->

---

# 64 800 клеток

<div class="mt-6 grid grid-cols-3 gap-6 text-center text-sm">

<div class="p-5 rounded-xl bg-blue-50">
<div class="text-5xl font-bold">180</div>
полос по широте
</div>

<div class="p-5 rounded-xl bg-green-50">
<div class="text-5xl font-bold">360</div>
клеток по долготе
</div>

<div class="p-5 rounded-xl bg-amber-50">
<div class="text-5xl font-bold">64 800</div>
тайлов всего
</div>

</div>

<div class="mt-6 text-lg">
180 × 360 = 64 800.
</div>

<div class="mt-3 text-sm opacity-70">
Многие тайлы пустые: в океане нет берега. Но строка в таблице есть у каждого.
</div>

<div class="mt-4 p-4 rounded-xl bg-gray-50 text-sm">
Пустой тайл хранится как <code>POLYGON EMPTY</code> — «здесь берега нет».
</div>

<!--
Число большое, но зато запрос смотрит только в один тайл.
-->

---

# tileShorelines.py: три шага

<div class="mt-4 grid grid-cols-2 gap-6 text-sm">

<div>

<div class="p-3 rounded-xl bg-blue-50 mb-2">
<b>1. Загрузить</b><br/>
<code>SELECT ... FROM shorelines WHERE level=1</code>
</div>

<div class="p-3 rounded-xl bg-green-50 mb-2">
<b>2. Разрезать</b><br/>
сначала на полосы, потом на клетки 1° × 1°
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b>3. Сохранить</b><br/>
в таблицу <code>tiled_shorelines</code>
</div>

</div>

<div>

```python
for iLat in range(-90, +90):
    tilePolys.append([])
    for iLong in range(-180, +180):
        tilePolys[-1].append([])

for n,shoreline in enumerate(shorelines):
    print("Splitting polygon {} of {}..."
          .format(n+1, len(shorelines)))
    # ... нарезаем ...
```

<div class="mt-2 p-3 rounded-xl bg-gray-50 text-xs">
Скрипт делает тяжёлую работу <b>один раз</b>,<br/>
чтобы каждый клик потом был быстрым.
</div>

</div>

</div>

<div class="mt-2 text-sm">
Это подготовка, а не запрос пользователя. Она может занять время.
</div>

<!--
Важно: тайлы — не «на лету». Их готовят заранее.
-->

---

# Рамка с запасом: expandRect

<div class="mt-3 grid grid-cols-2 gap-6 text-sm">

<div>

```python
MAX_DISTANCE = 100000  # 100 км

bMinLat,bMinLong,bMaxLat,bMaxLong = \
    expandRect(iLat, iLong,
               iLat+1, iLong+1,
               MAX_DISTANCE)

bounds = Polygon([
  (bMinLong, bMinLat),
  (bMinLong, bMaxLat),
  (bMaxLong, bMaxLat),
  (bMaxLong, bMinLat),
  (bMinLong, bMinLat)])
```

</div>

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
<b><code>expandRect</code></b> берёт клетку<br/>
и «надувает» её на 100 км.
</div>

<div class="p-3 rounded-xl bg-green-50">
Внутри — <code>pyproj.Geod</code>:<br/>
идём на север, восток, юг и запад.
</div>

<div class="p-3 rounded-xl bg-amber-50">
У полюсов и на 180°<br/>
расширение аккуратно ограничивается.
</div>

<div class="p-3 rounded-xl bg-gray-50">
Потом берег пересекается<br/>
с этой большой рамкой.
</div>

</div>

</div>

<div class="mt-2 text-xs opacity-60">
Четыре направления: <code>geod.fwd</code> и <code>geod.inv</code>.
</div>

<!--
Проще говоря: вокруг клетки рисуем рамку с полями 100 км.
-->

---

# Склеиваем кусочки: cascaded_union

<div class="mt-4 grid grid-cols-2 gap-6 items-center text-sm">

<div>

<div class="p-3 rounded-xl bg-blue-50 mb-2">
В одной клетке может быть<br/>
<b>много</b> кусочков берега.
</div>

<div class="p-3 rounded-xl bg-green-50 mb-2">
<code>cascaded_union</code> склеивает их<br/>
в одну фигуру.
</div>

<div class="p-3 rounded-xl bg-amber-50">
Так в строке тайла лежит<br/>
<b>один</b> <code>outline</code>.
</div>

</div>

<div class="text-center">

<svg viewBox="0 0 260 180" class="w-full">
  <rect width="260" height="180" fill="#fafafa"/>
  <path d="M20 120 Q60 60 110 100 T180 70" fill="none"
        stroke="#2e7d32" stroke-width="5"/>
  <path d="M60 145 Q110 90 160 140" fill="none"
        stroke="#2e7d32" stroke-width="5"/>
  <path d="M120 40 Q170 20 220 55" fill="none"
        stroke="#2e7d32" stroke-width="5"/>
  <text x="130" y="168" text-anchor="middle" style="font-size:11px" fill="#555">много кусочков → одна фигура</text>
</svg>

</div>

</div>

<div class="mt-2 text-sm">
В Shapely 2 это же умеет <code>unary_union</code>; старое имя <code>cascaded_union</code> ещё работает.
</div>

<!--
Не надо запоминать имя функции. Идея: склеить всё в один пазл.
-->

---

# Новая таблица

<div class="mt-3 grid grid-cols-2 gap-6 text-sm">

<div>

```sql
CREATE TABLE tiled_shorelines (
  intLat  INTEGER,
  intLong INTEGER,
  outline GEOMETRY(GEOMETRY, 4326),
  PRIMARY KEY (intLat, intLong)
)

CREATE INDEX tiledShorelineIndex
ON tiled_shorelines USING GIST(outline)
```

</div>

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
<b><code>intLat</code>, <code>intLong</code></b><br/>
адрес клетки: целые градусы.
</div>

<div class="p-3 rounded-xl bg-green-50">
<b>Одна строка = один тайл.</b><br/>
64 800 строк.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b>GIST</b> по <code>outline</code> —<br/>
быстрый поиск по форме.
</div>

<div class="p-3 rounded-xl bg-red-50">
Скрипт <b>удаляет и создаёт</b><br/>
<code>tiled_shorelines</code> заново.
</div>

</div>

</div>

<div class="mt-3 p-3 rounded-xl bg-gray-50 text-sm">
Ключ <code>(intLat, intLong)</code> не даёт сделать два тайла с одним адресом.
</div>

<!--
intLat/intLong — как номер квартиры: по ним находим нужную клетку.
-->

---

# showResults: одна клетка вместо всего мира

<div class="mt-3 grid grid-cols-2 gap-6 text-sm">

<div>

```python
iLat = int(round(latitude))
iLong = int(round(longitude))

subSelect = (
  "(SELECT outline FROM tiled_shorelines"
  " WHERE (intLat={})".format(iLat) +
  " AND (intLong={})".format(iLong) +
  ") AS shorelines")

imgFile = mapGenerator.generateMap(
    subSelect, minLong, minLat,
    maxLong, maxLat,
    MAX_WIDTH, MAX_HEIGHT,
    points=points)
```

</div>

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
Клик → <code>latitude</code>, <code>longitude</code>.
</div>

<div class="p-3 rounded-xl bg-green-50">
<b><code>round</code></b> выбирает<br/>
ближайший целый градус — адрес тайла.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b>Подзапрос</b> отдаёт Mapnik<br/>
только одну строку таблицы.
</div>

<div class="p-3 rounded-xl bg-gray-50">
Запас 100 км спасает,<br/>
если точка стоит у края клетки.
</div>

</div>

</div>

<div class="mt-2 text-sm">
Вместо «все берега мира» — «берег одной клетки». Поэтому быстрее.
</div>

<!--
Подзапрос — как таблица из одной строки. Mapnik не знает, что это подзапрос.
-->

---

# Быстрее, но есть цена

<div class="mt-4 grid grid-cols-2 gap-4 text-sm">

<div class="p-4 rounded-xl bg-green-50">
<b>Плюсы</b><br/>
• один тайл на клик<br/>
• меньше данных для Mapnik<br/>
• быстрее ответ<br/>
• можно кэшировать
</div>

<div class="p-4 rounded-xl bg-amber-50">
<b>Минусы</b><br/>
• готовить тайлы долго<br/>
• таблица большая (64 800)<br/>
• только <code>level=1</code><br/>
• запас всего 100 км
</div>

</div>

<div class="mt-5 p-4 rounded-xl bg-red-50 text-sm">
<b>Что потеряли:</b> в тайлах только главный берег (<code>level=1</code>).
Озёра, острова в озёрах и пруды (уровни 2–4) остаются в <code>shorelines</code>,
но карта результатов их не рисует.
</div>

<div class="mt-3 text-sm opacity-70">
Это осознанный обмен: скорость против детализации.
</div>

<!--
Не продавать тайлы как «всё лучше». Это компромисс.
-->

---
layout: section
---

# ✂️ Часть 2. Шов на 180°

## Почему карта рвётся и как это починить

---

# Почему карта рвётся?

<div class="mt-3 grid grid-cols-2 gap-6 items-center text-sm">

<div>

<div class="p-3 rounded-xl bg-blue-50 mb-2">
Земля — <b>круглая</b>.
</div>

<div class="p-3 rounded-xl bg-green-50 mb-2">
Карта — <b>плоская</b>.<br/>
Её разрезали по 180-му меридиану.
</div>

<div class="p-3 rounded-xl bg-amber-50">
Страна, которая пересекает разрез,<br/>
появляется на <b>двух краях</b> карты.
</div>

</div>

<div class="text-center">

<svg viewBox="0 0 300 210" class="w-full">
  <rect x="10" y="30" width="280" height="150" fill="#e3f2fd"
        stroke="#1565c0" stroke-width="2"/>
  <path d="M20 80 Q50 60 75 85 L70 140 Q45 150 25 130 Z"
        fill="#ef9a9a" stroke="#b71c1c" stroke-width="2"/>
  <path d="M225 70 Q260 55 285 85 L280 145 Q250 155 230 135 Z"
        fill="#ef9a9a" stroke="#b71c1c" stroke-width="2"/>
  <text x="42" y="172" style="font-size:10px" fill="#b71c1c">часть 1</text>
  <text x="235" y="172" style="font-size:10px" fill="#b71c1c">часть 2</text>
  <path d="M150 30 V180" stroke="#555" stroke-width="2" stroke-dasharray="6 4"/>
  <text x="150" y="24" text-anchor="middle" style="font-size:10px" fill="#555">180°</text>
</svg>

</div>

</div>

<div class="mt-2 text-sm">
Как конфета, разрезанная пополам: половинки лежат далеко друг от друга.
</div>

<!--
Не углубляться в геодезию. Достаточно: разрез на карте.
-->

---

# Сдвиг на 360°

<div class="mt-2 grid grid-cols-2 gap-4 items-center text-sm">

<div class="text-center">

<div class="text-sm font-bold mb-1">до</div>
<svg viewBox="0 0 240 150" class="w-full">
  <rect x="10" y="20" width="220" height="100" fill="#e3f2fd"
        stroke="#1565c0" stroke-width="2"/>
  <path d="M18 45 Q40 30 60 50 L55 95 Q32 100 20 85 Z"
        fill="#ef9a9a" stroke="#b71c1c" stroke-width="2"/>
  <path d="M182 45 Q205 30 225 50 L220 95 Q198 100 185 85 Z"
        fill="#ef9a9a" stroke="#b71c1c" stroke-width="2"/>
  <path d="M120 20 V120" stroke="#555" stroke-width="2" stroke-dasharray="5 4"/>
</svg>

</div>

<div class="text-center">

<div class="text-sm font-bold mb-1">после</div>
<svg viewBox="0 0 240 150" class="w-full">
  <rect x="10" y="20" width="220" height="100" fill="#e3f2fd"
        stroke="#1565c0" stroke-width="2"/>
  <path d="M120 45 Q145 30 165 50 L160 95 Q138 100 125 85 Z"
        fill="#ef9a9a" stroke="#b71c1c" stroke-width="2"/>
  <path d="M178 45 Q200 30 220 50 L215 95 Q195 100 182 85 Z"
        fill="#ef9a9a" stroke="#b71c1c" stroke-width="2"/>
  <path d="M100 75 H150" stroke="#c62828" stroke-width="3"/>
  <text x="125" y="65" text-anchor="middle" style="font-size:10px" fill="#b71c1c">+360°</text>
</svg>

</div>

</div>

<div class="mt-3 text-sm">
<b>360°</b> — полный круг. Мы переносим часть на другой край,
и на плоской карте она оказывается <b>рядом</b> с остальными.
</div>

<!--
Сдвиг не меняет место на Земле — только то, где оно нарисовано на карте.
-->

---

# adjust_for_antimeridian

<div class="mt-3 grid grid-cols-2 gap-6 text-sm">

<div>

```python
outline = shapely.wkt.loads(wkt)

if outline.geom_type != "MultiPolygon":
    return wkt

minLong,minLat,maxLong,maxLat = outline.bounds
if minLong >= -160 or maxLong <= 160:
    return wkt

# для каждой части:
#   left  = ближе к -180
#   right = ближе к +180

# если частей слева больше:
#   правые части сдвигаем на -360
# иначе:
#   левые части сдвигаем на +360
```

</div>

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
<b>Только MultiPolygon.</b><br/>
Одна цельная фигура не обрабатывается.
</div>

<div class="p-3 rounded-xl bg-green-50">
<b>Только если страна</b><br/>
касается обоих краёв:<br/>
<code>minLong &lt; -160</code> и <code>maxLong &gt; 160</code>.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b>Части делятся на left/right</b><br/>
по расстоянию до -180 и +180.
</div>

<div class="p-3 rounded-xl bg-purple-50">
<b>Сдвиг через <code>translate</code></b><br/>
из <code>shapely.affinity</code>.
</div>

</div>

</div>

<div class="mt-2 text-sm">
Антарктида, которая тянется через весь мир, остаётся как есть.
</div>

<!--
Это упрощённый пересказ алгоритма, не полный код.
Главное: разделить части и сдвинуть одну группу.
-->

---

# Кого и куда двигаем?

<div class="mt-5 grid grid-cols-2 gap-6 text-sm">

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
Для каждой части считаем:<br/>
<b>расстояние до левого края</b> и<br/>
<b>до правого края</b>.
</div>

<div class="p-3 rounded-xl bg-green-50">
Часть ближе к -180 → <b>left</b>.<br/>
Часть ближе к +180 → <b>right</b>.
</div>

<div class="p-3 rounded-xl bg-amber-50">
Считаем, каких частей больше.
</div>

</div>

<div class="space-y-2">

<div class="p-3 rounded-xl bg-purple-50">
<b>Больше left</b> → правые части<br/>
сдвигаем на <b>-360</b>.
</div>

<div class="p-3 rounded-xl bg-pink-50">
<b>Больше right</b> → левые части<br/>
сдвигаем на <b>+360</b>.
</div>

<div class="p-3 rounded-xl bg-gray-50">
Склеиваем всё обратно<br/>
в <code>MultiPolygon</code>.
</div>

</div>

</div>

<div class="mt-4 p-4 rounded-xl bg-gray-50 text-sm">
<b>Важно:</b> <code>import_world_borders.py</code> выбирает сторону
по <b>числу частей</b>, а не по площади.
</div>

<!--
Это решение автора книги. Оно не идеально, но работает для набора.
-->

---

# shiftSplitCountries.py

<div class="mt-4 grid grid-cols-2 gap-6 text-sm">

<div>

```python
cursor.execute(
  "SELECT name,id,ST_AsText(outline) "
  "FROM countries "
  "WHERE (ST_XMin(outline::geometry) < -160) "
  "AND (ST_XMax(outline::geometry) > 160)")

for name,id,wkt in countries_to_split:
    outline = shapely.wkt.loads(wkt)
    # считает площадь слева и справа
    if area_on_left > area_on_right:
        print("  left")
    else:
        print("  right")
```

</div>

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
Скрипт <b>находит</b> страны,<br/>
которые пересекают 180°.
</div>

<div class="p-3 rounded-xl bg-green-50">
Считает, сколько площади<br/>
слева и справа.
</div>

<div class="p-3 rounded-xl bg-red-50">
<b>Но ничего не меняет!</b><br/>
Только печатает <code>left</code> / <code>right</code>.
</div>

<div class="p-3 rounded-xl bg-amber-50">
В базе данные остаются<br/>
как были. Это <b>диагностика</b>,<br/>
а не исправление.
</div>

</div>

</div>

<div class="mt-3 p-3 rounded-xl bg-gray-50 text-sm">
Не жди, что после запуска карта станет правильной. Для этого нужен
<code>import_world_borders.py</code>.
</div>

<!--
Самая большая ловушка главы: имя обещает «shift/split», а скрипт только смотрит.
-->

---

# Переимпорт стран

<div class="mt-4 grid grid-cols-2 gap-6 text-sm">

<div>

```python
cursor.execute("DELETE FROM countries")

for i in range(layer.GetFeatureCount()):
    feature = layer.GetFeature(i)
    name = feature.GetField("NAME")
    wkt = feature.GetGeometryRef().ExportToWkt()

    wkt = adjust_for_antimeridian(name, wkt)

    cursor.execute(
      "INSERT INTO countries (name, outline) "
      "VALUES (%s, ST_GeometryFromText(%s, 4326))",
      (name, wkt))
```

</div>

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
Это версия <code>import_world_borders.py</code><br/>
из главы 09.
</div>

<div class="p-3 rounded-xl bg-green-50">
Перед вставкой вызывается<br/>
<code>adjust_for_antimeridian</code>.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b>246 стран</b> загружаются заново.
</div>

<div class="p-3 rounded-xl bg-red-50">
Старые страны <b>удаляются</b>.<br/>
Не запускай на данных, которые нужны.
</div>

</div>

</div>

<div class="mt-2 text-xs opacity-60">
Верхние <code>ALTER TABLE</code> в файле закомментированы — они не выполняются.
</div>

<!--
Этот скрипт действительно меняет данные, в отличие от shiftSplitCountries.
-->

---

# Зачем это всё?

<div class="mt-6 grid grid-cols-3 gap-4 text-sm text-left">

<div class="p-4 rounded-xl bg-blue-50">
<div class="text-3xl">🗺️</div>
<b>Карта не рвётся</b><br/>
Страна на 180°<br/>
выглядит целой.
</div>

<div class="p-4 rounded-xl bg-green-50">
<div class="text-3xl">🔎</div>
<b>Поиск не врёт</b><br/>
Клик и рамка<br/>
не уезжают за край.
</div>

<div class="p-4 rounded-xl bg-amber-50">
<div class="text-3xl">🧩</div>
<b>Мир понятнее</b><br/>
Части страны<br/>
стоят рядом.
</div>

</div>

<div class="mt-8 text-lg">
Шов на карте — это не «ошибка Python»,<br/>
а <b>граница плоской карты</b>. Её надо обходить.
</div>

<!--
Ключевая мысль: проблема геометрическая, а не программная.
-->

---
layout: section
---

# 🔍 Часть 3. Лупа

## Shift + клик: приблизить карту

---

# Обычный клик и Shift+клик

<div class="mt-5 grid grid-cols-2 gap-8 text-left text-base">

<div class="p-6 rounded-2xl bg-blue-50">
<div class="text-4xl">👆</div>
<b>Обычный клик</b><br/>
Выбрать точку и найти места<br/>
в радиусе 10 миль.
<div class="mt-2 text-sm opacity-70">
Форма уходит в <code>showResults.py</code>.
</div>
</div>

<div class="p-6 rounded-2xl bg-green-50">
<div class="text-4xl">🔍</div>
<b>Shift + клик</b><br/>
Приблизить карту вокруг точки.
<div class="mt-2 text-sm opacity-70">
Страница перезагружается<br/>
с новым окном и <code>zoom+1</code>.
</div>
</div>

</div>

<div class="mt-6 text-lg">
Одна картинка — два разных действия.
</div>

<div class="mt-3 text-sm opacity-70">
Это делает маленький JavaScript прямо в HTML, без Leaflet и OpenLayers.
</div>

<!--
Shift — «волшебная лупа». Обычный клик — «указка».
-->

---

# JS-код: поймать Shift

<div class="mt-3 grid grid-cols-2 gap-6 text-sm">

<div>

```javascript
function onClick(e) {
  e = e || window.event;
  if (e.shiftKey) {
    // ... взять x, y, bbox, zoom ...
    var new_zoom = parseInt(zoom, 10) + 1;
    window.location.href = 'selectArea.py'
      + '?countryID=' + countryID
      + '&minLat=' + minLat
      + '&maxLat=' + maxLat
      + '&minLong=' + minLong
      + '&maxLong=' + maxLong
      + '&zoom=' + new_zoom
      + '&x=' + offsetX
      + '&y=' + offsetY;
    return false;
  } else {
    return true;
  }
}
```

</div>

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
<b><code>e.shiftKey</code></b> —<br/>
нажата ли Shift.
</div>

<div class="p-3 rounded-xl bg-green-50">
<b>Перезагрузка</b> идёт в<br/>
<code>selectArea.py</code> с параметрами.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b><code>zoom + 1</code></b><br/>
каждый раз ближе.
</div>

<div class="p-3 rounded-xl bg-red-50">
<b><code>return false</code></b> отменяет<br/>
обычный клик по картинке.
</div>

</div>

</div>

<div class="mt-2 text-sm">
Для обычного клика возвращается <code>true</code> — и форма уходит в поиск.
</div>

<!--
return false/true — маленькая деталь с большим эффектом.
-->

---

# Как считается зум

<div class="mt-3 grid grid-cols-2 gap-6 text-sm">

<div>

```python
xFract = float(click_x) / float(mapWidth)
longitude = minLong + xFract * (maxLong - minLong)

yFract = float(click_y) / float(mapHeight)
latitude = minLat + (1 - yFract) * (maxLat - minLat)

width  = (maxLong - minLong) / (2 ** zoom)
height = (maxLat - minLat) / (2 ** zoom)

minLong = longitude - width / 2
maxLong = longitude + width / 2
minLat  = latitude - height / 2
maxLat  = latitude + height / 2
```

</div>

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
Сначала клик превращается<br/>
в координату.
</div>

<div class="p-3 rounded-xl bg-green-50">
<b><code>2 ** zoom</code></b> —<br/>
во сколько раз уменьшить окно.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b>zoom 0</b> — вся страна;<br/>
<b>zoom 1</b> — вдвое меньше;<br/>
<b>zoom 2</b> — ещё вдвое.
</div>

<div class="p-3 rounded-xl bg-purple-50">
Новое окно центрируется<br/>
на точке клика.
</div>

</div>

</div>

<div class="mt-2 text-sm opacity-70">
После этого карта рисуется заново — уже с другим <code>minLong/maxLong</code>.
</div>

<!--
2**zoom — это 1, 2, 4, 8... Каждый Shift+клик уменьшает окно вдвое.
-->

---

# Зум-схема

<div class="mt-4 grid grid-cols-2 gap-6 items-center text-sm">

<div class="text-center">

<svg viewBox="0 0 300 230" class="w-full">
  <rect x="10" y="20" width="280" height="180" fill="#e3f2fd"
        stroke="#1565c0" stroke-width="2"/>
  <rect x="60" y="55" width="180" height="110" fill="none"
        stroke="#2e7d32" stroke-width="2" stroke-dasharray="6 4"/>
  <rect x="105" y="80" width="90" height="60" fill="none"
        stroke="#ef6c00" stroke-width="2" stroke-dasharray="6 4"/>
  <circle cx="150" cy="110" r="5" fill="#c62828"/>
  <text x="145" y="45" style="font-size:10px" fill="#2e7d32">zoom 1</text>
  <text x="145" y="72" style="font-size:10px" fill="#ef6c00">zoom 2</text>
  <text x="160" y="105" style="font-size:10px" fill="#b71c1c">клик</text>
</svg>

</div>

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
<b>zoom 0</b> — страна целиком.
</div>

<div class="p-3 rounded-xl bg-green-50">
<b>zoom 1</b> — окно вдвое меньше.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b>zoom 2</b> — ещё вдвое меньше.
</div>

<div class="p-3 rounded-xl bg-gray-50">
Каждый Shift+клик<br/>
приближает к точке.
</div>

</div>

</div>

<div class="mt-2 text-sm">
Красная точка остаётся в центре, а рамка сжимается вокруг неё.
</div>

<!--
Показать руками: сложить лист бумаги вокруг точки.
-->

---

# Что происходит с картой

<div class="mt-4 grid grid-cols-3 gap-4 text-sm text-left">

<div class="p-4 rounded-xl bg-blue-50">
<div class="text-3xl">📐</div>
<b>Пропорции</b><br/>
Ширина и высота окна<br/>
уменьшаются одинаково.
</div>

<div class="p-4 rounded-xl bg-green-50">
<div class="text-3xl">🖼️</div>
<b>Размер</b><br/>
Карта снова вписывается<br/>
в 600 × 400.
</div>

<div class="p-4 rounded-xl bg-amber-50">
<div class="text-3xl">📝</div>
<b>Скрытые поля</b><br/>
Новый bbox и zoom<br/>
уходят в форму.
</div>

</div>

<div class="mt-6 text-lg">
Зум — это не «увеличение картинки». Это <b>новое окно</b> с новыми координатами.
</div>

<div class="mt-3 text-sm opacity-70">
Поэтому карта остаётся чёткой: сервер рисует её заново из базы.
</div>

<!--
Важно: не растягиваем пиксели, а меняем географическое окно.
-->

---
layout: section
---

# 🧰 Часть 4. Собираем

## Порядок работы и ловушки

---

# Порядок работы

<div class="mt-3 grid grid-cols-2 gap-4 text-sm">

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
<b>1.</b> База <code>distal</code> и данные<br/>
из главы 08: <code>countries</code>,
<code>shorelines</code>, <code>places</code>.
</div>

<div class="p-3 rounded-xl bg-green-50">
<b>2.</b> Запусти <code>import_world_borders.py</code><br/>
из главы 09 — страны с поправкой на 180°.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b>3.</b> Запусти <code>tileShorelines.py</code><br/>
— создаст <code>tiled_shorelines</code>.
</div>

<div class="p-3 rounded-xl bg-purple-50">
<b>4.</b> Запусти <code>webserver.py</code><br/>
из папки <code>Chapter 09/Windows</code>.
</div>

</div>

<div class="space-y-2">

<div class="p-3 rounded-xl bg-pink-50">
<b>5.</b> Открой
<code>http://localhost:8000/cgi-bin/selectCountry.py</code>.
</div>

<div class="p-3 rounded-xl bg-gray-50">
<b>6.</b> Обычный клик — поиск.<br/>
<b>Shift + клик</b> — приблизить.
</div>

<div class="p-3 rounded-xl bg-red-50">
<b>Без шага 3</b> карта результатов<br/>
не найдёт <code>tiled_shorelines</code>.
</div>

<div class="p-3 rounded-xl bg-amber-50">
В архиве нет <code>data/</code>, базы и Mapnik.<br/>
Это учебный код, а не готовый сервис.
</div>

</div>

</div>

<!--
Порядок: база → страны → тайлы → сервер → браузер.
-->

---

# Ловушки главы 09

<div class="mt-2 grid grid-cols-2 gap-3 text-xs">

<div class="p-3 rounded-xl bg-red-50">
<b>1. Пароль <code>"..."</code></b><br/>
Во всех скриптах заглушки.
</div>

<div class="p-3 rounded-xl bg-red-50">
<b>2. Нет <code>data/</code> и базы</b><br/>
Нужны данные из главы 08.
</div>

<div class="p-3 rounded-xl bg-red-50">
<b>3. Mapnik 2 не установлен</b><br/>
Старый API; библиотеки нет.
</div>

<div class="p-3 rounded-xl bg-red-50">
<b>4. Неверный shebang</b><br/>
<code>#!/usr/local/bin/python3</code><br/>
здесь такого пути нет.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b>5. <code>tileShorelines.py</code> тяжёлый</b><br/>
Много памяти и времени;<br/>
64 800 вставок.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b>6. Только <code>level=1</code></b><br/>
Озёра и острова в озёрах<br/>
не попадут в тайлы.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b>7. <code>shiftSplitCountries.py</code></b><br/>
Только печатает left/right,<br/>
не меняет базу.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b>8. <code>cascaded_union</code></b><br/>
Старое имя; в Shapely 2<br/>
есть <code>unary_union</code>.
</div>

<div class="p-3 rounded-xl bg-gray-100">
<b>9. Тайл по <code>round</code></b><br/>
Запас 100 км спасает<br/>
у края клетки.
</div>

<div class="p-3 rounded-xl bg-gray-100">
<b>10. <code>mapCache</code> растёт</b><br/>
Старые PNG не удаляются.
</div>

</div>

<div class="mt-2 text-xs opacity-70">
Это учебный код из книги. Не «чинить» всё сразу — сначала понять, что мешает.
</div>

<!--
10 ловушек — это нормально для главы про оптимизацию.
-->

---

# Что запомнить

<div class="mt-5 grid grid-cols-2 gap-4 text-left text-sm">

<div class="p-4 rounded-xl bg-blue-50">🧩 <b>Тайл</b> — клетка 1° × 1° с запасом 100 км</div>
<div class="p-4 rounded-xl bg-green-50">🧮 <b>64 800</b> тайлов: 180 × 360</div>
<div class="p-4 rounded-xl bg-amber-50">⚡ <b>Один тайл</b> на клик вместо всей таблицы</div>
<div class="p-4 rounded-xl bg-pink-50">✂️ <b>180°</b> — шов плоской карты</div>
<div class="p-4 rounded-xl bg-purple-50">🔄 <b>±360°</b> переносит часть страны на другой край</div>
<div class="p-4 rounded-xl bg-teal-50">🔍 <b>Shift+клик</b> — новое окно, не растяжение</div>
<div class="p-4 rounded-xl bg-orange-50">📉 <b>Скорость</b> — за счёт подготовки и упрощения</div>
<div class="p-4 rounded-xl bg-gray-100">🧠 <b>Данные</b> решают, что показывает карта</div>

</div>

<div class="mt-8 text-xl">
Быстрая карта = <b>маленькие кусочки</b> + <b>правильные края</b>.
</div>

<!--
Финальная формула: тайлы + 180° + зум.
-->

---

# Проверь себя

<div class="mt-4 space-y-3 text-left text-base">

<div class="p-4 rounded-xl bg-blue-50">
<b>1.</b> Зачем вокруг тайла нужен запас 100 км,
если сама клетка всего 1°?
</div>

<div class="p-4 rounded-xl bg-green-50">
<b>2.</b> Почему <code>showResults.py</code> выбирает тайл
по <code>round(latitude)</code>, а не ищет по всей таблице?
</div>

<div class="p-4 rounded-xl bg-amber-50">
<b>3.</b> Почему <code>shiftSplitCountries.py</code> не исправляет карту,
хотя называется «shift/split»?
</div>

<div class="p-4 rounded-xl bg-purple-50">
<b>4.</b> Чем Shift+клик отличается от обычного клика?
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
<b>1.</b> Точка может стоять у края клетки. Запас 100 км
гарантирует, что берег рядом попадёт в кадр.
</div>

<div class="p-4 rounded-xl bg-green-50">
<b>2.</b> Потому что в <code>tiled_shorelines</code> уже готовые клетки.
Одна строка вместо тысяч береговых фигур — быстрее.
</div>

<div class="p-4 rounded-xl bg-amber-50">
<b>3.</b> Он только <b>считает и печатает</b> left/right.
В базе ничего не меняет. Настоящая поправка — в
<code>import_world_borders.py</code>.
</div>

<div class="p-4 rounded-xl bg-purple-50">
<b>4.</b> Обычный клик ищет места. Shift+клик приближает карту:
окно уменьшается в <code>2 ** zoom</code> раз.
</div>

</div>

<div class="mt-3 text-xs opacity-70">
Ещё вопрос: почему в тайлах только <code>level=1</code>?
Потому что это главный берег; озёра и острова в озёрах — отдельные уровни,
и их оставили в подробной таблице.
</div>

<!--
Если ответы не сошлись — вернуться к слайдам про тайлы и shift.
-->

---

# Словарик

<div class="mt-3 grid grid-cols-2 gap-3 text-left text-xs">

<div class="p-3 rounded-xl bg-blue-50">
<b>Тайл</b><br/>
Клетка карты 1° × 1°.
</div>

<div class="p-3 rounded-xl bg-green-50">
<b>Запас</b><br/>
100 км вокруг тайла.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b><code>intLat</code>, <code>intLong</code></b><br/>
Адрес тайла.
</div>

<div class="p-3 rounded-xl bg-purple-50">
<b><code>tiled_shorelines</code></b><br/>
Таблица готовых тайлов.
</div>

<div class="p-3 rounded-xl bg-pink-50">
<b>Антимеридиан</b><br/>
Линия 180°.
</div>

<div class="p-3 rounded-xl bg-orange-50">
<b><code>translate</code></b><br/>
Сдвиг фигуры на 360°.
</div>

<div class="p-3 rounded-xl bg-teal-50">
<b><code>MultiPolygon</code></b><br/>
Страна из нескольких частей.
</div>

<div class="p-3 rounded-xl bg-gray-100">
<b><code>cascaded_union</code></b><br/>
Склейка кусочков (старое имя).
</div>

<div class="p-3 rounded-xl bg-blue-50">
<b>Зум</b><br/>
Новое, меньшее окно карты.
</div>

<div class="p-3 rounded-xl bg-green-50">
<b><code>2 ** zoom</code></b><br/>
Во сколько раз меньше окно.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b>Shift+клик</b><br/>
Приблизить вокруг точки.
</div>

<div class="p-3 rounded-xl bg-purple-50">
<b>Предобработка</b><br/>
Тяжёлая работа заранее.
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
<b>1. Нарисуй тайл</b><br/>
Возьми клетку 1° × 1°.<br/>
Сколько примерно километров в стороне?
</div>

<div class="p-4 rounded-xl bg-green-50 mb-3">
<b>2. Сдвинь конфету</b><br/>
Нарисуй страну на двух краях карты.<br/>
Перенеси одну часть на 360°.
</div>

<div class="p-4 rounded-xl bg-amber-50">
<b>3. Посчитай зум</b><br/>
Окно 10° шириной. После двух Shift+кликов<br/>
какая ширина? <span class="opacity-70">Ответ: 10 / 2² = 2,5°.</span>
</div>

</div>

<div>

<div class="p-4 rounded-xl bg-gray-50 mb-3">
<b>Что проверить в коде:</b><br/>
• <code>tileShorelines.py</code> — только <code>level=1</code>;<br/>
• <code>showResults.py</code> — подзапрос к одному тайлу;<br/>
• <code>selectArea.py</code> — <code>2 ** zoom</code>;<br/>
• <code>import_world_borders.py</code> — <code>translate</code>.
</div>

<div class="p-4 rounded-xl bg-red-50 mb-3">
<b>Осторожно:</b> без данных, базы и Mapnik<br/>
приложение не запустится. Это учебный архив.
</div>

<div class="p-4 rounded-xl bg-blue-50">
<b>Но идею можно проверить на бумаге:</b><br/>
клетки, конфета и лупа.
</div>

</div>

</div>

<!--
Не обещать запуск «из коробки». Зато идеи можно проверить руками.
-->

---

# Домашнее задание

<div class="mt-4 grid grid-cols-2 gap-4 text-left text-sm">

<div class="p-4 rounded-xl bg-blue-50">
<b>1. Сетка</b><br/>
Нарисуй карту и раздели её на клетки.<br/>
Сколько клеток получилось?
</div>

<div class="p-4 rounded-xl bg-green-50">
<b>2. Шов</b><br/>
Придумай страну, которая пересекает 180°.<br/>
Покажи, как её сдвинуть.
</div>

<div class="p-4 rounded-xl bg-amber-50">
<b>3. Лупа</b><br/>
Нарисуй три рамки: zoom 0, 1, 2.<br/>
Какая в два раза меньше?
</div>

<div class="p-4 rounded-xl bg-purple-50">
<b>4. Цена скорости</b><br/>
Что мы теряем, когда оставляем<br/>
только <code>level=1</code>?
</div>

</div>

<div class="mt-6 text-lg">
Главное: быстрая карта — это <b>компромисс</b> между скоростью и детализацией.
</div>

<!--
Задание 4 — главное: понять trade-off, а не просто запомнить код.
-->

---
layout: center
class: text-center
---

# Карта без швов

<div class="mt-6 text-xl">
64 800 тайлов.<br/>
Один клик — одна клетка.<br/>
Один сдвиг — и страна целая.
</div>

<div class="mt-8 text-5xl">🧩 → ⚡ → 🔍</div>

<div class="mt-8 text-sm opacity-60">
По материалам главы 09 книги «Python Geospatial Development», 3-е издание.<br/>
Схемы упрощены; данные <code>data/</code>, база и Mapnik в архиве отсутствуют.
</div>

<div class="mt-5 text-sm opacity-40">
А теперь придумай свою клетку для карты. 🙂
</div>

<!--
Закрыть вопросом: какую ещё тяжёлую работу можно сделать заранее?
-->
