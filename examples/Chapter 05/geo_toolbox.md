---
theme: default
title: "Карта — это конструктор"
info: |
  Разбор девяти скриптов из Chapter 05 книги «Python Geospatial Development».
  Рамка, общая граница, длина, проекция, датум, компас, окрестности и высоты —
  простыми словами, с картинками и настоящими числами.
class: text-center
transition: slide-left
mdc: true
---

# 🧰 Карта — это конструктор

## Девять инструментов, чтобы задавать карте вопросы

<div class="mt-10 text-lg opacity-80">
Глава 05 · OGR · Shapely · pyproj · GDAL
</div>

<div class="mt-3 text-base opacity-60">
По книге «Python Geospatial Development», 3-е издание
</div>

<div class="mt-8 text-sm opacity-50">
Понятно и без подготовки — даже если тебе 8 лет
</div>

<!--
План занятия: карта — это набор фигур; фигуры можно измерять.
Сначала спрашиваем «где?», потом «что общего?», «сколько?»,
«как перевести координаты?», «куда идти?», «что рядом?», «как высоко?».
-->

---
layout: center
class: text-center
---

# Карта — это не картинка 🙂

<div class="mt-6 text-lg">
В компьютере карта — это набор <b>фигур</b> и <b>чисел</b>.
</div>

<div class="mt-8 grid grid-cols-3 gap-6 text-left text-base">

<div class="p-5 rounded-2xl bg-red-50">
<div class="text-4xl">📍</div>
<b>Точка</b><br/>
Одно место:<br/>
«здесь стоит памятник»
</div>

<div class="p-5 rounded-2xl bg-blue-50">
<div class="text-4xl">➖</div>
<b>Линия</b><br/>
Дорога, река,<br/>
граница
</div>

<div class="p-5 rounded-2xl bg-green-50">
<div class="text-4xl">⬛</div>
<b>Полигон</b><br/>
Страна, озеро,<br/>
город
</div>

</div>

<div class="mt-10 text-lg">
Если это фигуры — их можно <b>измерять</b>, <b>резать</b> и <b>сравнивать</b>.<br/>
Как детали конструктора 🧱
</div>

<!--
Спросить: что можно узнать про страну, если у тебя есть только её контур?
Подвести к ответам: где она, с кем граничит, какая граница длинная.
-->

---

# Где живут фигуры?

## В шейп-файле — «коробке» из четырёх файлов

<div class="mt-6 grid grid-cols-2 gap-4 text-sm">

<div class="p-4 rounded-xl bg-blue-50">
<b><code>.shp</code></b> — сами фигуры:<br/>
точки, линии, полигоны
</div>

<div class="p-4 rounded-xl bg-green-50">
<b><code>.shx</code></b> — оглавление:<br/>
быстро найти нужную фигуру
</div>

<div class="p-4 rounded-xl bg-amber-50">
<b><code>.dbf</code></b> — подписи:<br/>
название, код страны, население
</div>

<div class="p-4 rounded-xl bg-purple-50">
<b><code>.prj</code></b> — правила:<br/>
как читать координаты
</div>

</div>

<div class="mt-6 grid grid-cols-2 gap-4 items-center">

<div>

```python
from osgeo import ogr

shapefile = ogr.Open("страны.shp")
layer = shapefile.GetLayer(0)
```

</div>

<div class="p-4 rounded-xl bg-gray-50 text-sm">
Потеряешь <code>.dbf</code> — останутся фигуры без имён.<br/>
Потеряешь <code>.prj</code> — компьютер забудет,<br/>
что означают числа.
</div>

</div>

<!--
Аналогия: настольная игра. .shp — поле, .dbf — карточки, .prj — правила.
OGR — библиотека, которая умеет открывать такие коробки.
-->

---
layout: center
---

# Адрес места — два числа

<div class="grid grid-cols-2 gap-8 items-center mt-2 text-left">

<div class="text-base">

<div class="p-4 rounded-xl bg-blue-50">
<b>Широта (lat)</b> — вверх-вниз.<br/>
0° — экватор, 90° — полюс.
</div>

<div class="p-4 rounded-xl bg-green-50 mt-3">
<b>Долгота (long)</b> — вправо-влево.<br/>
0° — Гринвич, плюс — восток, минус — запад.
</div>

<div class="mt-3 p-3 rounded-xl bg-amber-50 text-sm">
Москва: <b>55.75, 37.62</b><br/>
Майами: <b>25.76, −80.19</b>
</div>

<div class="mt-3 text-sm opacity-70">
Обычно пишут <b>сначала широту</b>, потом долготу.<br/>
Но в скриптах часто наоборот: <code>long, lat</code>.
Смотри на подписи!
</div>

</div>

<div class="text-center">

<svg viewBox="0 0 260 210" class="w-full">
  <rect x="0" y="0" width="260" height="210" rx="10" fill="#fafafa"/>
  <rect x="30" y="25" width="200" height="140" fill="#e8f5e9"
        stroke="#2e7d32" stroke-width="1.5"/>
  <g stroke="#c8e6c9" stroke-width="1">
    <path d="M70 25 L70 165 M110 25 L110 165 M150 25 L150 165 M190 25 L190 165"/>
    <path d="M30 55 L230 55 M30 85 L230 85 M30 115 L230 115 M30 145 L230 145"/>
  </g>
  <line x1="30" y1="85" x2="230" y2="85" stroke="#64b5f6"
        stroke-width="1.5" stroke-dasharray="5 4"/>
  <circle cx="170" cy="70" r="6" fill="#c62828"/>
  <path d="M170 70 L230 70" stroke="#c62828" stroke-width="1.5"
        stroke-dasharray="3 3"/>
  <path d="M170 70 L170 165" stroke="#c62828" stroke-width="1.5"
        stroke-dasharray="3 3"/>
  <text x="186" y="62" style="font-size:10px" fill="#b71c1c">долгота</text>
  <text x="176" y="158" style="font-size:10px" fill="#b71c1c">широта</text>
  <text x="8" y="89" style="font-size:9px" fill="#0d47a1">0°</text>
  <text x="34" y="20" style="font-size:9px" fill="#0d47a1">север</text>
</svg>

<div class="text-sm opacity-70">
Два числа — и место найдено.
</div>

</div>

</div>

<!--
Спросить: «Где ты живёшь?» — и попросить назвать два числа.
Широта отвечает «высоко или низко», долгота — «лево или право».
Важно: в книгах и навигаторах порядок lat, long, а в этих скриптах —
часто long, lat (так удобнее pyproj и Shapely). Всегда смотри на подписи.
-->

---

# Один рецепт на все девять скриптов

<div class="mt-8 grid grid-cols-3 gap-6 text-left text-base">

<div class="p-5 rounded-2xl bg-blue-50">
<div class="text-3xl">📖</div>
<b>1. Прочитать</b><br/>
<code>ogr.Open</code><br/>
<code>gdal.Open</code>
</div>

<div class="p-5 rounded-2xl bg-green-50">
<div class="text-3xl">🧮</div>
<b>2. Посчитать</b><br/>
рамка, пересечение,<br/>
расстояние, буфер
</div>

<div class="p-5 rounded-2xl bg-amber-50">
<div class="text-3xl">💾</div>
<b>3. Показать</b><br/>
<code>print</code> или<br/>
новый шейп-файл
</div>

</div>

<div class="mt-8 text-lg">
Вопросы разные — порядок работы <b>всегда одинаковый</b>.
</div>

<div class="mt-4 p-4 rounded-xl bg-gray-50 text-sm inline-block">
OGR читает и пишет файлы · Shapely считает фигуры ·
pyproj считает по шарику Земли · GDAL читает растр
</div>

<!--
Это главный слайд для запоминания: не набор функций, а порядок действий.
-->

---

# Девять вопросов — девять скриптов

<div class="text-xs">

| № | Вопрос | Скрипт | Что получается |
|---|--------|--------|----------------|
| 1 | Где находится страна? | `calcBoundingBoxes.py` | рамка из четырёх чисел |
| 2 | Что общего у двух стран? | `calcCommonBorder.py` | линия границы |
| 3 | Сколько километров у контура? | `calcBorderLength.py` | число в километрах |
| 4 | …а это точно длина? | `calcFeatureLengths.py` | копия № 2 ⚠️ |
| 5 | Как перевести метры в градусы? | `changeProjection.py` | новый шейп-файл |
| 6 | Как перейти на другой датум? | `changeDatum.py` | новый шейп-файл |
| 7 | Куда придёшь на запад? | `findShoshone.py` | новая точка |
| 8 | Какой парк рядом с городом? | `findNearbyParks.py` | список пар |
| 9 | Сколько клеток каждой высоты? | `histogram.py` | таблица «высота → число» |

</div>

<div class="mt-4 text-sm opacity-70">
Семь частей — девять скриптов. Скрипт № 4 — близнец № 2: это не ошибка в твоей голове, а ошибка книги. 🙃
</div>

<!--
Не пугаться девяти файлов: это девять вопросов к одной и той же карте.
-->

---
layout: section
---

# 🖼️ Часть 1. Рамка

## «Где находится страна?»

---

# Рамка вокруг страны

<div class="grid grid-cols-2 gap-8 items-center mt-2">

<div>

Представь, что страну надо<br/>
повесить на стену.<br/>
Сначала — <b>рамка</b>.

```python
envelope = geometry.GetEnvelope()

minLong, maxLong = envelope[0], envelope[1]
minLat, maxLat = envelope[2], envelope[3]
```

<div class="mt-4 p-4 rounded-xl bg-green-50 text-sm">
<b>GetEnvelope</b> — четыре числа:<br/>
самый западный и восточный край,<br/>
самый южный и северный край.
</div>

</div>

<div class="text-center">

<svg viewBox="0 0 260 200" class="w-full">
  <rect x="0" y="0" width="260" height="200" rx="10" fill="#fafafa"/>
  <path d="M70 40 L120 30 L165 60 L180 110 L150 160 L95 155 L60 105 Z"
        fill="#a5d6a7" stroke="#2e7d32" stroke-width="2"/>
  <rect x="60" y="30" width="120" height="130"
        fill="none" stroke="#c62828" stroke-width="2" stroke-dasharray="7 5"/>
  <text x="64" y="24" style="font-size:11px" fill="#b71c1c">maxLat</text>
  <text x="64" y="176" style="font-size:11px" fill="#b71c1c">minLat</text>
  <text x="186" y="98" style="font-size:11px" fill="#b71c1c">maxLong</text>
  <text x="18" y="98" style="font-size:11px" fill="#b71c1c">minLong</text>
  <text x="105" y="195" style="font-size:10px" fill="#616161">страна</text>
</svg>

<div class="text-sm opacity-70">
Рамка всегда <b>больше</b> страны —<br/>
она не умеет повторять изгибы.
</div>

</div>

</div>

<!--
Аналогия: обвести страну прямоугольником по крайним точкам.
Рамка нужна, чтобы быстро понять, в какой кусок карты смотреть.
-->

---

# Что напечатал скрипт

<div class="mt-2 text-sm opacity-70">
Выбрали три строки из 246 — по одной на каждый случай.
</div>

<div class="mt-4 grid grid-cols-3 gap-4 text-left text-sm">

<div class="p-4 rounded-xl bg-blue-50">
<div class="text-2xl">🇦🇫</div>
<b>Афганистан</b><br/>
<code>lat = 29.4061..38.4721</code><br/>
<code>long = 60.5042..74.9157</code>
</div>

<div class="p-4 rounded-xl bg-green-50">
<div class="text-2xl">🇻🇦</div>
<b>Ватикан</b><br/>
<code>lat = 41.901..41.908</code><br/>
<code>long = 12.445..12.457</code><br/>
<span class="opacity-70">рамка ≈ 1 × 0,8 км</span>
</div>

<div class="p-4 rounded-xl bg-red-50">
<div class="text-2xl">🇷🇺</div>
<b>Россия</b><br/>
<code>lat = 41.196..81.852</code><br/>
<code>long = −180..180</code><br/>
<span class="opacity-70">рамка — весь мир!</span>
</div>

</div>

<div class="mt-6 p-4 rounded-xl bg-amber-50 text-sm">
<b>Почему у России рамка на весь мир?</b>
Страна перешагивает 180-й меридиан.
Часть её лежит «слева» от линии перемены дат, часть — «справа».
Компьютер честно берёт крайние числа и получает −180…180.
</div>

<div class="mt-3 text-sm opacity-70">
У США та же история из-за Алеутских островов: <code>−179.142..179.777</code>.
</div>

<!--
Главный вывод: рамка — грубая подсказка, а не точный портрет.
Спросить: у какой страны рамка самая маленькая? (Ватикан.)
-->

---

# Рамка умеет не всё

<div class="mt-6 grid grid-cols-3 gap-5 text-left text-sm">

<div class="p-5 rounded-xl bg-blue-50">
<div class="text-3xl">📦</div>
<b>Показать, куда смотреть</b><br/>
Быстро: «эта страна где-то здесь».
</div>

<div class="p-5 rounded-xl bg-amber-50">
<div class="text-3xl">🚫</div>
<b>Не измерить площадь</b><br/>
Внутри рамки много пустого места.
</div>

<div class="p-5 rounded-xl bg-red-50">
<div class="text-3xl">🌍</div>
<b>Ломается на 180°</b><br/>
Страна через меридиан —<br/>
рамка на весь мир.
</div>

</div>

<div class="mt-8 text-lg">
Рамка отвечает на вопрос <b>«где примерно?»</b>,<br/>
но не отвечает на вопрос <b>«какая она?»</b>.
</div>

<div class="mt-4 text-sm opacity-60">
Поэтому у нас есть остальные восемь инструментов.
</div>

<!--
Мини-проверка: рамка Ватикана 1 × 0,8 км — правда ли это площадь?
Нет, это размер прямоугольника вокруг.
-->

---
layout: section
---

# ✂️ Часть 2. Ножницы

## «Что общего у двух стран?»

---

# Общая граница — это пересечение

<div class="grid grid-cols-2 gap-8 items-center mt-2">

<div>

Две страны стоят рядом.<br/>
Общей <b>площади</b> у них нет —<br/>
есть только общая <b>линия</b>.

```python
thailand = shapely.wkt.loads(
    geometry.ExportToWkt())

myanmar = shapely.wkt.loads(
    geometry.ExportToWkt())

commonBorder = thailand.intersection(myanmar)
```

<div class="mt-3 p-4 rounded-xl bg-green-50 text-sm">
<b>intersection</b> — «общая часть».<br/>
Как две прозрачные наклейки:<br/>
там, где они легли друг на друга, — граница.
</div>

</div>

<div class="text-center">

<svg viewBox="0 0 260 200" class="w-full">
  <rect x="0" y="0" width="260" height="200" rx="10" fill="#fafafa"/>
  <path d="M18 35 L108 22 L124 95 L92 178 L12 166 Z"
        fill="#fff59d" stroke="#f9a825" stroke-width="2" opacity="0.85"/>
  <path d="M108 22 L244 38 L248 158 L92 178 L124 95 Z"
        fill="#b3e5fc" stroke="#0277bd" stroke-width="2" opacity="0.85"/>
  <path d="M108 22 L124 95 L92 178" fill="none"
        stroke="#c62828" stroke-width="6"/>
  <text x="18" y="194" style="font-size:11px" fill="#f57f17">Таиланд</text>
  <text x="196" y="194" style="font-size:11px" fill="#01579b">Мьянма</text>
  <text x="132" y="112" style="font-size:11px" fill="#b71c1c">граница</text>
</svg>

<div class="text-sm opacity-70">
Красная линия принадлежит<br/>
<b>обеим</b> странам сразу.
</div>

</div>

</div>

<!--
Ключевая мысль: граница — не «вещь внутри страны», а общая часть двух стран.
Поэтому ищем пересечение, а не что-то внутри одной.
-->

---

# Что получилось у Таиланда и Мьянмы

<div class="mt-4 grid grid-cols-3 gap-4 text-center">

<div class="p-5 rounded-2xl bg-blue-50">
<div class="text-3xl font-bold">460</div>
<div class="text-sm">точек в линии</div>
</div>

<div class="p-5 rounded-2xl bg-green-50">
<div class="text-3xl font-bold">15,88°</div>
<div class="text-sm">длина в градусах (так считает Shapely)</div>
</div>

<div class="p-5 rounded-2xl bg-amber-50">
<div class="text-3xl font-bold">1730,6 км</div>
<div class="text-sm">если измерить по шарику</div>
</div>

</div>

<div class="mt-6 grid grid-cols-2 gap-4 items-center">

<div>

```python
# так выглядит граница в WKT
LINESTRING (98.74 10.34,
            98.75 10.38,
            ...)
```

</div>

<div class="p-4 rounded-xl bg-red-50 text-sm">
<b>15,88° — это не 15 километров!</b><br/>
Градус — единица угла, а не длины.<br/>
Один и тот же градус на карте<br/>
означает разные расстояния.
</div>

</div>

<div class="mt-4 text-sm">
Результат сохраняется в <code>common-border/border.shp</code> —
это настоящий шейп-файл с одной линией.
</div>

<div class="mt-2 text-sm opacity-70">
15,88° и 1730,6 км — <b>два разных измерения</b> одной и той же линии:
одно в градусах, другое по поверхности Земли. Скрипт сам градусы в километры не переводит.
</div>

<!--
Мостик к следующей части: как из градусов получить километры.
-->

---

# Осторожно: папка исчезает

<div class="mt-4 grid grid-cols-2 gap-6 items-center">

<div>

```python
if os.path.exists("common-border"):
    shutil.rmtree("common-border")
os.mkdir("common-border")
```

<div class="mt-3 text-sm">
При каждом запуске скрипт <b>удаляет</b> папку<br/>
<code>common-border/</code> и создаёт её заново.
</div>

</div>

<div class="p-5 rounded-xl bg-amber-50 text-sm">
<b>Правило:</b> не храни в этой папке ничего ценного.<br/><br/>
Так же стирают свои папки
<code>changeProjection.py</code> и <code>changeDatum.py</code>.
</div>

</div>

<div class="mt-6 p-4 rounded-xl bg-blue-50 text-sm">
<b>WKT</b> — способ записать фигуру буквами:
<code>LINESTRING (долгота широта, ...)</code>.
Так Shapely и OGR понимают друг друга:
один умеет считать, другой — хранить.
</div>

<!--
Не «чинить» это поведение: так задумано в учебном примере.
Просто знать и не класть туда свои файлы.
-->

---
layout: section
---

# 📐 Часть 3. Верёвочка

## «Сколько километров?»

---

# Почему нельзя просто вычесть координаты

<div class="grid grid-cols-2 gap-8 items-center mt-2">

<div>

Земля — шар. Один градус<br/>
у экватора длинный,<br/>
а у полюса — короткий.

<div class="mt-4 text-sm">

| Широта | 1° по долготе |
|--------|----------------|
| 0° (экватор) | 111,3 км |
| 35° | 91,3 км |
| 60° (Петербург) | 55,8 км |
| 80° | 19,4 км |

</div>

</div>

<div class="text-center">

<svg viewBox="0 0 260 220" class="w-full">
  <rect x="0" y="0" width="260" height="220" rx="10" fill="#e3f2fd"/>
  <circle cx="130" cy="120" r="76" fill="#bbdefb" stroke="#1565c0" stroke-width="2"/>
  <ellipse cx="130" cy="120" rx="76" ry="26" fill="none"
           stroke="#64b5f6" stroke-width="1.5" stroke-dasharray="4 4"/>
  <path d="M58 78 Q130 40 202 78" fill="none" stroke="#c62828" stroke-width="3"/>
  <circle cx="58" cy="78" r="5" fill="#b71c1c"/>
  <circle cx="202" cy="78" r="5" fill="#b71c1c"/>
  <text x="96" y="30" style="font-size:11px" fill="#b71c1c">верёвочка</text>
  <text x="88" y="214" style="font-size:11px" fill="#0d47a1">Земля — шар</text>
</svg>

<div class="text-sm opacity-70">
Расстояние считают <b>по поверхности шара</b>,<br/>
а не по прямой сквозь Землю.
</div>

</div>

</div>

<!--
Проверить вместе: 1° широты всегда ≈ 111 км, а 1° долготы сжимается к полюсам.
Поэтому «вычесть координаты» — неправильно.
-->

---

# `geod.inv`: две точки → расстояние

<div class="grid grid-cols-2 gap-8 items-center mt-2">

<div>

```python
geod = pyproj.Geod(ellps="WGS84")

angle1, angle2, distance = geod.inv(
    long1, lat1, long2, lat2)

totLength += distance
```

<div class="mt-3 p-4 rounded-xl bg-green-50 text-sm">
<b>inv</b> — «обратная задача»:<br/>
даны две точки — найди расстояние<br/>
и направление между ними.
</div>

<div class="mt-3 text-sm">
Скрипт идёт по линии точка за точкой<br/>
и <b>складывает</b> кусочки, как верёвочку.
</div>

</div>

<div class="p-4 rounded-xl bg-blue-50 text-sm">

<b>Настоящий вывод</b> (файл `TM_WORLD_BORDERS-0.3.shp`):

```
Total length of feature 0 is 127.28 km
Total length of feature 1 is 7264.69 km
Total length of feature 2 is 2514.76 km
```

<div class="mt-2 opacity-80">
0 — Антигуа и Барбуда,<br/>
1 — Алжир,<br/>
2 — Азербайджан.
</div>

</div>

</div>

<div class="mt-4 text-sm opacity-70">
Скрипт считает длину <b>всех контуров</b> страны: берег, сухопутные границы, острова.
Это не «длина границы с соседом», а «периметр страны».
</div>

<!--
Уточнить: у островного государства это в основном береговая линия.
Числа настоящие, получены запуском на данных из архива.
-->

---

# Как скрипт разбирает фигуру

<div class="grid grid-cols-2 gap-8 items-center mt-2">

<div>

Полигон — это «матрёшка»:<br/>
полигон → кольца → точки.

```python
def getLineSegmentsFromGeometry(geometry):
    segments = []
    if geometry.GetPointCount() > 0:
        # собрать точки в линию
        ...
    for i in range(geometry.GetGeometryCount()):
        segments.extend(
            getLineSegmentsFromGeometry(
                geometry.GetGeometryRef(i)))
    return segments
```

<div class="mt-3 p-4 rounded-xl bg-amber-50 text-sm">
Функция <b>заходит внутрь</b> и вглубь,<br/>
пока не соберёт все кусочки линий.
</div>

</div>

<div class="text-center">

<svg viewBox="0 0 250 210" class="w-full">
  <rect x="8" y="8" width="72" height="72" rx="8" fill="#c8e6c9" stroke="#2e7d32" stroke-width="2"/>
  <text x="20" y="100" style="font-size:10px" fill="#1b5e20">полигон</text>

  <rect x="92" y="8" width="72" height="72" rx="8" fill="#fff9c4" stroke="#f9a825" stroke-width="2"/>
  <circle cx="110" cy="26" r="3" fill="#f57f17"/>
  <circle cx="146" cy="26" r="3" fill="#f57f17"/>
  <circle cx="146" cy="62" r="3" fill="#f57f17"/>
  <circle cx="110" cy="62" r="3" fill="#f57f17"/>
  <text x="100" y="100" style="font-size:10px" fill="#f57f17">кольцо</text>

  <g fill="#1565c0">
    <circle cx="200" cy="20" r="4"/>
    <circle cx="220" cy="32" r="4"/>
    <circle cx="228" cy="56" r="4"/>
    <circle cx="214" cy="72" r="4"/>
    <circle cx="192" cy="64" r="4"/>
    <circle cx="184" cy="40" r="4"/>
  </g>
  <text x="188" y="100" style="font-size:10px" fill="#0d47a1">точки</text>

  <path d="M82 44 L90 44" stroke="#546e7a" stroke-width="2"/>
  <path d="M166 44 L176 44" stroke="#546e7a" stroke-width="2"/>

  <text x="24" y="140" style="font-size:11px" fill="#37474f">Внутри могут быть дырки —</text>
  <text x="24" y="158" style="font-size:11px" fill="#37474f">их границы тоже считаются.</text>
  <text x="24" y="184" style="font-size:11px" fill="#b71c1c">Складываем все кусочки.</text>
</svg>

</div>

</div>

<!--
Рекурсия здесь — просто «загляни внутрь и вглубь».
Не нужно объяснять стек вызовов; достаточно идеи матрёшки.
-->

---

# ⚠️ Ловушка: два одинаковых файла

<div class="grid grid-cols-2 gap-6 mt-2">

<div class="p-4 rounded-xl bg-red-50 text-sm">

<div class="text-base font-bold"><code>calcFeatureLengths.py</code> — это копия</div>

Внутри **тот же самый код**, что в
`calcCommonBorder.py`: Таиланд, Мьянма
и общая граница.

Файлы совпадают **до последнего байта**.

Скрипт ничего не печатает и создаёт
`common-border/`.

</div>

<div class="p-4 rounded-xl bg-amber-50 text-sm">

<div class="text-base font-bold">И ещё одна путаница</div>

`calcBorderLength.py` при неверном запуске пишет:

```
Usage: calcFeatureLengths.py <shapefile>
```

Подсказка называет **другой** файл.

<div class="mt-4 p-3 rounded-xl bg-white/70">
<b>Что делать?</b><br/>
Сверить имя, размер и содержимое.<br/>
Настоящая длина — в <code>calcBorderLength.py</code>.
</div>

</div>

</div>

<div class="mt-6 text-lg">
Правило на будущее: <b>имя файла — не гарантия</b>.<br/>
Открой и посмотри, что внутри, прежде чем верить названию.
</div>

<div class="mt-3 text-sm opacity-70">
Это ошибка книги при копировании, а не поломка Python.<br/>
Архив учебный: не «исправляй» копию без просьбы — просто знай, где настоящая длина.
</div>

<!--
Хороший урок про чтение чужого кода: сверить имя и содержимое.
Настоящая длина — в calcBorderLength.py.
-->

---
layout: section
---

# 🔄 Часть 4. Калька

## «Как перевести координаты?»

---

# Одно место — две записи

<div class="grid grid-cols-2 gap-8 items-center mt-2">

<div>

Майами можно записать<br/>
в <b>метрах</b> от условной точки<br/>
или в <b>градусах</b> на глобусе.

```python
srcProjection = osr.SpatialReference()
srcProjection.SetUTM(17)        # метры

dstProjection = osr.SpatialReference()
dstProjection.SetWellKnownGeogCS("WGS84")

transform = osr.CoordinateTransformation(
    srcProjection, dstProjection)
```

<div class="mt-3 p-4 rounded-xl bg-green-50 text-sm">
<b>Clone</b> — скопировать фигуру,<br/>
чтобы не испортить оригинал.
</div>

</div>

<div class="p-4 rounded-xl bg-blue-50 text-sm text-center">

<b>UTM, зона 17</b>

`581 047 м, 2 849 543 м`

<div class="text-2xl my-2">↕</div>

<b>WGS84</b>

`−80.1918°, 25.7617°`

<div class="mt-2 opacity-70">
Одно и то же место.<br/>
Как рост: 130 см или 1 м 30 см.
</div>

</div>

</div>

<div class="mt-4 text-sm opacity-70">
UTM — «линейка» в метрах. WGS84 — «линейка» в градусах.
Числа разные, место одно.
</div>

<!--
Аналогия: рост можно записать в сантиметрах и в дюймах.
Место не изменилось — изменилась только запись.
-->

---

# `changeProjection.py`: рецепт из четырёх шагов

<div class="grid grid-cols-2 gap-6 mt-2">

<div>

```python
srcFile = ogr.Open("miami/miami.shp")
srcLayer = srcFile.GetLayer(0)

# создать новый шейп-файл
dstFile = driver.CreateDataSource(
    "miami-reprojected/miami.shp")
dstLayer = dstFile.CreateLayer("layer", dstProjection)

for i in range(srcLayer.GetFeatureCount()):
    geometry = srcLayer.GetFeature(i).GetGeometryRef()
    newGeometry = geometry.Clone()
    newGeometry.Transform(transform)
    # записать в новый файл
```

</div>

<div class="text-sm">

<div class="p-4 rounded-xl bg-blue-50 mb-3">
<b>1.</b> Открыть старый файл<br/>
<b>2.</b> Создать новый с нужной системой<br/>
<b>3.</b> Каждую фигуру пересчитать<br/>
<b>4.</b> Записать в новый файл
</div>

<div class="p-4 rounded-xl bg-red-50">
Папка <code>miami-reprojected/</code><br/>
удаляется при каждом запуске.
</div>

<div class="mt-3 p-4 rounded-xl bg-amber-50">
Файла <code>miami/miami.shp</code> в архиве нет —<br/>
скрипт показывает <b>приём</b>, а не готовый результат.
</div>

</div>

</div>

<!--
Важно: исходный файл не трогаем. Всегда пишем в новую папку.
-->

---

# `changeDatum.py`: другая «нулевая точка»

<div class="grid grid-cols-2 gap-8 items-center mt-2">

<div>

```python
srcDatum = osr.SpatialReference()
srcDatum.SetWellKnownGeogCS("NAD27")

dstDatum = osr.SpatialReference()
dstDatum.SetWellKnownGeogCS("WGS84")

transform = osr.CoordinateTransformation(
    srcDatum, dstDatum)
```

<div class="mt-3 p-4 rounded-xl bg-blue-50 text-sm">
<b>Датум</b> — договорённость,<br/>
от какой точки и формы Земли<br/>
отсчитывать координаты.
</div>

</div>

<div>

<div class="p-4 rounded-xl bg-amber-50 text-sm">
NAD27 и WGS84 — две разные договорённости.<br/>
Разница — <b>десятки метров</b>.
</div>

<div class="mt-3 p-4 rounded-xl bg-green-50 text-sm">
Для пешехода — мелочь.<br/>
Для карты дома или дороги — уже важно.
</div>

<div class="mt-3 p-4 rounded-xl bg-gray-50 text-sm">
Оба скрипта — <b>один рецепт</b>:<br/>
открыть → создать → пересчитать → записать.
</div>

<div class="mt-3 text-sm opacity-70">
<code>roads/roads.shp</code> → <code>roads-reprojected/</code>
</div>

</div>

</div>

<!--
Не углубляться в математику датумов. Главное: «перевести адрес»
и «сохранить в новый файл, не трогая старый».
-->

---
layout: section
---

# 🧭 Часть 5. Компас

## «Куда придёшь, если идти на запад?»

---

# `findShoshone.py`: идём на запад

<div class="grid grid-cols-2 gap-8 items-center mt-2">

<div>

```python
distance = 132.7 * 1000   # метры
angle    = 270.0          # 270° = запад

geod = pyproj.Geod(ellps="WGS84")
newLong, newLat, invAngle = geod.fwd(
    longitude, latitude,
    angle, distance)
```

<div class="mt-3 p-4 rounded-xl bg-green-50 text-sm">
<b>fwd</b> — «прямая задача»:<br/>
даны точка, направление и расстояние —<br/>
найди, куда придёшь.
</div>

<div class="mt-3 text-sm">
Раньше искали расстояние по двум точкам (<b>inv</b>),<br/>
теперь — точку по расстоянию (<b>fwd</b>).<br/>
Задачи обратные друг другу. 🙂
</div>

</div>

<div class="text-center">

<svg viewBox="0 0 260 200" class="w-full">
  <rect x="0" y="0" width="260" height="200" rx="10" fill="#e8f5e9"/>
  <circle cx="205" cy="100" r="7" fill="#2e7d32"/>
  <circle cx="55" cy="88" r="7" fill="#c62828"/>
  <path d="M198 100 L68 89" stroke="#1565c0" stroke-width="3"
        stroke-dasharray="8 5"/>
  <path d="M74 84 L64 89 L74 94" fill="#1565c0"/>
  <text x="178" y="122" style="font-size:11px" fill="#1b5e20">Shoshone</text>
  <text x="24" y="110" style="font-size:11px" fill="#b71c1c">финиш</text>
  <text x="104" y="78" style="font-size:11px" fill="#0d47a1">132,7 км</text>
  <text x="98" y="170" style="font-size:11px" fill="#0d47a1">← 270° (запад)</text>
</svg>

<div class="p-3 rounded-xl bg-blue-50 text-sm">
<b>35.9730, −116.2711</b><br/>
→<br/>
<b>35.9640, −117.7423</b><br/>
<span class="opacity-70">Долгота стала меньше:<br/>мы ушли на запад.</span>
</div>

</div>

</div>

<!--
Проверить компас: 0° север, 90° восток, 180° юг, 270° запад.
Запад — это минус по долготе.
-->

---

# Компас: четыре главных числа

<div class="grid grid-cols-2 gap-8 items-center mt-2">

<div class="text-center">

<svg viewBox="0 0 230 230" class="w-full">
  <circle cx="115" cy="115" r="95" fill="#f5f5f5" stroke="#90a4ae" stroke-width="2"/>
  <circle cx="115" cy="115" r="4" fill="#37474f"/>
  <path d="M115 30 L115 200" stroke="#b0bec5" stroke-width="1" stroke-dasharray="4 4"/>
  <path d="M30 115 L200 115" stroke="#b0bec5" stroke-width="1" stroke-dasharray="4 4"/>
  <path d="M115 35 L115 115" stroke="#c62828" stroke-width="4"/>
  <path d="M115 35 L108 52 L115 47 L122 52 Z" fill="#c62828"/>
  <text x="106" y="22" style="font-size:12px" fill="#b71c1c">0° север</text>
  <text x="178" y="120" style="font-size:12px" fill="#0d47a1">90°</text>
  <text x="106" y="220" style="font-size:12px" fill="#0d47a1">180°</text>
  <text x="24" y="120" style="font-size:12px" fill="#0d47a1">270°</text>
  <path d="M115 115 L45 115" stroke="#1565c0" stroke-width="4"/>
  <path d="M45 115 L62 108 L57 115 L62 122 Z" fill="#1565c0"/>
</svg>

</div>

<div class="text-sm">

<div class="p-4 rounded-xl bg-blue-50 mb-3">
<b>0°</b> — север · <b>90°</b> — восток<br/>
<b>180°</b> — юг · <b>270°</b> — запад
</div>

<div class="p-4 rounded-xl bg-green-50 mb-3">
Идёшь на запад — <b>долгота уменьшается</b>.<br/>
Идёшь на восток — увеличивается.
</div>

<div class="p-4 rounded-xl bg-amber-50">
Скрипт ищет место с именем <b>Shoshone</b><br/>
типа «Populated Place» в штате Калифорния,<br/>
а потом делает один шаг на 132,7 км.
</div>

</div>

</div>

<!--
Мини-игра: «Сделай шаг на север — что произойдёт с широтой?»
Ответ: широта увеличится.
-->

---
layout: section
---

# 🎈 Часть 6. Шарик

## «Какой парк рядом с городом?»

---

# `buffer`: надуваем город

<div class="grid grid-cols-2 gap-8 items-center mt-2">

<div>

```python
MAX_DISTANCE = 0.1   # в градусах, ~10 км

outline = shapely.wkt.loads(
    geometry.ExportToWkt())

dilatedOutline = outline.buffer(MAX_DISTANCE)
urbanAreas[name] = dilatedOutline

# ...
if urbanArea.contains(pt):
    print(parkName, "is in or near", urbanName)
```

<div class="mt-3 p-4 rounded-xl bg-green-50 text-sm">
<b>buffer</b> — «надуть» фигуру, как шарик.<br/>
<b>contains</b> — «лежит ли точка внутри».
</div>

</div>

<div class="text-center">

<svg viewBox="0 0 260 200" class="w-full">
  <rect x="0" y="0" width="260" height="200" rx="10" fill="#fafafa"/>
  <circle cx="125" cy="98" r="70" fill="#e3f2fd" stroke="#64b5f6"
          stroke-width="2" stroke-dasharray="6 4"/>
  <path d="M88 82 L125 64 L158 90 L148 124 L100 130 Z"
        fill="#c8e6c9" stroke="#2e7d32" stroke-width="2"/>
  <circle cx="163" cy="62" r="5" fill="#c62828"/>
  <circle cx="80" cy="135" r="5" fill="#c62828"/>
  <circle cx="212" cy="132" r="5" fill="#9e9e9e"/>
  <text x="178" y="42" style="font-size:10px" fill="#b71c1c">парк рядом</text>
  <text x="198" y="150" style="font-size:10px" fill="#616161">далеко</text>
  <text x="100" y="190" style="font-size:10px" fill="#0d47a1">город + 10 км</text>
</svg>

</div>

</div>

<div class="mt-4 text-sm opacity-70">
0,1° — это ≈ <b>11 км</b> с севера на юг и ≈ <b>9 км</b> с запада на восток
(на широте Калифорнии). Поэтому «шарик» получается чуть овальным — для учебной задачи это нормально.
</div>

<!--
buffer(0.1) — не круг в километрах, а «0,1 градуса» вокруг фигуры.
Для точных километров нужна проекция, но для «примерно рядом» сойдёт.
-->

---

# Как это работает целиком

<div class="mt-4 grid grid-cols-3 gap-5 text-left text-sm">

<div class="p-5 rounded-xl bg-blue-50">
<div class="text-3xl">🏙️</div>
<b>1. Города</b><br/>
Читаем шейп-файл городских
агломераций и «надуваем» каждый.
</div>

<div class="p-5 rounded-xl bg-green-50">
<div class="text-3xl">🌳</div>
<b>2. Парки</b><br/>
Читаем текстовый файл
<code>CA_Features_XXXX.txt</code>
и берём только тип «Park».
</div>

<div class="p-5 rounded-xl bg-amber-50">
<div class="text-3xl">✅</div>
<b>3. Проверка</b><br/>
Для каждого парка смотрим,
попала ли точка в «надутый» город.
</div>

</div>

<div class="mt-6 p-4 rounded-xl bg-gray-50 text-sm">
Скрипт проверяет <b>каждый парк у каждого города</b>.
Если городов и парков много, это долго —
как перебирать все пары носков в ящике. 🧦
</div>

<div class="mt-3 text-sm opacity-70">
Файла <code>tl_2015_us_cbsa.shp</code> и <code>CA_Features_XXXX.txt</code>
в архиве нет, поэтому результат скрипта здесь не показан.
</div>

<!--
Идея «надутого города» — приблизительная: парк может быть в 9 км,
но не попасть в овал, или наоборот. Для точности считают расстояние.
-->

---
layout: section
---

# 🏔️ Часть 7. Считалка

## «Сколько клеток каждой высоты?»

---

# Растр — это мозаика из чисел

<div class="grid grid-cols-2 gap-8 items-center mt-2">

<div>

```python
dataset = gdal.Open("l10g")
band = dataset.GetRasterBand(1)

scanline = band.ReadRaster(
    minX, y, width, 1,
    width, 1, gdalconst.GDT_Int16)

values = struct.unpack(fmt, scanline)

for value in values:
    histogram[value] = histogram.get(value, 0) + 1
```

<div class="mt-3 p-4 rounded-xl bg-blue-50 text-sm">
Каждая клетка растра — <b>одно число</b>:<br/>
высота в этом месте.
</div>

</div>

<div class="text-center">

<svg viewBox="0 0 250 220" class="w-full">
  <rect x="10" y="10" width="150" height="150" fill="#e8f5e9" stroke="#2e7d32"/>
  <g stroke="#a5d6a7" stroke-width="1">
    <path d="M35 10 L35 160 M60 10 L60 160 M85 10 L85 160 M110 10 L110 160 M135 10 L135 160"/>
    <path d="M10 35 L160 35 M10 60 L160 60 M10 85 L160 85 M10 110 L160 110 M10 135 L160 135"/>
  </g>
  <g style="font-size:9px" fill="#1b5e20" text-anchor="middle">
    <text x="22" y="30">12</text><text x="47" y="30">14</text><text x="72" y="30">18</text><text x="97" y="30">22</text><text x="122" y="30">26</text><text x="147" y="30">31</text>
    <text x="22" y="55">10</text><text x="47" y="55">12</text><text x="72" y="55">15</text><text x="97" y="55">19</text><text x="122" y="55">23</text><text x="147" y="55">28</text>
    <text x="22" y="80">8</text><text x="47" y="80">10</text><text x="72" y="80">13</text><text x="97" y="80">17</text><text x="122" y="80">21</text><text x="147" y="80">25</text>
    <text x="22" y="105">9</text><text x="47" y="105">11</text><text x="72" y="105">14</text><text x="97" y="105">18</text><text x="122" y="105">22</text><text x="147" y="105">27</text>
    <text x="22" y="130">13</text><text x="47" y="130">16</text><text x="72" y="130">20</text><text x="97" y="130">25</text><text x="122" y="130">30</text><text x="147" y="130">35</text>
    <text x="22" y="155">17</text><text x="47" y="155">21</text><text x="72" y="155">26</text><text x="97" y="155">32</text><text x="122" y="155">38</text><text x="147" y="155">44</text>
  </g>
  <text x="30" y="178" style="font-size:10px" fill="#37474f">клетки = высоты</text>

  <g fill="#1565c0">
    <rect x="178" y="130" width="14" height="30"/>
    <rect x="196" y="110" width="14" height="50"/>
    <rect x="214" y="80" width="14" height="80"/>
    <rect x="232" y="40" width="14" height="120"/>
  </g>
  <text x="176" y="178" style="font-size:10px" fill="#0d47a1">сколько</text>
</svg>

<div class="text-xs opacity-60">Пример сетки: числа условные</div>

</div>

</div>

<!--
struct.unpack — это «распаковка» байтов в числа.
Не пугать: строчка fmt = "<" + ("h" * width) означает
«прочитать width целых чисел со знаком».
-->

---

# Что считает `histogram.py`

<div class="grid grid-cols-2 gap-8 items-center mt-2">

<div>

Скрипт смотрит на кусочек карты:

<div class="mt-3 p-4 rounded-xl bg-amber-50 text-sm">
широта <b>−48…−33</b><br/>
долгота <b>165…179</b><br/>
<span class="opacity-70">Это район Новой Зеландии и Тасманова моря 🇳🇿</span>
</div>

<div class="mt-3 p-4 rounded-xl bg-blue-50 text-sm">
Читает растр <b>по строчке</b>, как книгу,<br/>
и складывает в словарь:<br/>
<b>высота → сколько клеток</b>.
</div>

</div>

<div>

<b>Пример вывода</b> (числа условные — файла `l10g` в архиве нет):

```
0     15234
12     8830
45      611
...
```

<div class="mt-3 text-sm opacity-70">
Слева — высота, справа — сколько клеток
её имеют. По этим числам можно нарисовать
горку-гистограмму.
</div>

</div>

</div>

<div class="mt-4 text-sm opacity-70">
Высоты бывают отрицательными: ниже уровня моря. Скрипт читает числа со знаком —
поэтому отрицательные значения не превращаются в мусор.
</div>

<!--
Если бы файл был: получилась бы таблица «высота → количество».
По ней видно, где равнина, а где горы.
В скрипте счёт ведётся через try/except; .get — короткая запись того же самого.
Прямоугольник 165..179°E, −48..−33°S — это Новая Зеландия и Тасманово море,
а не Тасмания: Тасмания лежит западнее, около 145°E.
-->

---

# Кто что умеет

<div class="mt-6 grid grid-cols-2 gap-5 text-left text-sm">

<div class="p-5 rounded-xl bg-blue-50">
<div class="text-3xl">📖</div>
<b>OGR</b><br/>
Открывает и записывает шейп-файлы,
читает поля и геометрию.
</div>

<div class="p-5 rounded-xl bg-green-50">
<div class="text-3xl">✂️</div>
<b>Shapely</b><br/>
Считает фигуры: пересечение,
буфер, «точка внутри».
</div>

<div class="p-5 rounded-xl bg-amber-50">
<div class="text-3xl">🌍</div>
<b>pyproj</b><br/>
Считает по шарику Земли:
расстояния, направления,
перевод координат.
</div>

<div class="p-5 rounded-xl bg-purple-50">
<div class="text-3xl">🏔️</div>
<b>GDAL</b><br/>
Читает растры: клетки,
высоты, строки пикселей.
</div>

</div>

<div class="mt-8 text-lg">
Девять инструментов — <b>четыре библиотеки</b>.<br/>
Каждая умеет одно, но хорошо.
</div>

<div class="mt-4 text-sm opacity-60">
Поэтому в скриптах они работают вместе: OGR достал фигуру →
Shapely посчитал → pyproj измерил → print показал.
</div>

<!--
Это карта зависимостей в голове: не нужно помнить функции,
достаточно помнить, кто за что отвечает.
-->

---

# Осторожно: четыре ловушки

<div class="mt-3 grid grid-cols-2 gap-4 text-left text-sm">

<div class="p-4 rounded-xl bg-red-50">
<b>1. Нет входного файла</b><br/>
<code>'NoneType' object has no attribute 'GetLayer'</code><br/>
<span class="opacity-70">Это «файл не найден», а не «сломался Python».</span>
</div>

<div class="p-4 rounded-xl bg-red-50">
<b>2. Папки удаляются</b><br/>
<code>common-border/</code>,
<code>roads-reprojected/</code>,
<code>miami-reprojected/</code> стираются при запуске.
</div>

<div class="p-4 rounded-xl bg-red-50">
<b>3. Два файла с одинаковым кодом</b><br/>
<code>calcFeatureLengths.py</code> — копия
<code>calcCommonBorder.py</code>.
</div>

<div class="p-4 rounded-xl bg-amber-50">
<b>4. Предупреждение GDAL</b><br/>
<code>FutureWarning</code> про <code>UseExceptions</code> —
это просто шум, не ошибка.
</div>

</div>

<div class="mt-4 p-4 rounded-xl bg-blue-50 text-sm">
<b>Почему «NoneType»?</b>
<code>ogr.Open</code> и <code>gdal.Open</code> не падают, если файла нет, —
они возвращают <b>None</b>. А <code>None.GetLayer()</code> уже ничего не умеет. 🙃
</div>

<div class="mt-3 text-sm opacity-70">
Полезная привычка: сначала проверь, что файл открылся, и только потом с ним работай.
</div>

<!--
Все четыре ловушки проверены запуском. Не «чинить» их без просьбы:
это архив учебных материалов из книги.
-->

---

# Проверь себя

<div class="mt-4 space-y-4 text-left text-base">

<div class="p-5 rounded-xl bg-blue-50">
<b>1.</b> У страны прямоугольная рамка от 10° до 20° по широте.
Можно ли по ней узнать площадь страны?
</div>

<div class="p-5 rounded-xl bg-green-50">
<b>2.</b> Ты идёшь на восток. Долгота увеличивается или уменьшается?
</div>

<div class="p-5 rounded-xl bg-amber-50">
<b>3.</b> Почему длину границы считают «по шарику», а не вычитают координаты?
</div>

</div>

<div class="mt-8 text-sm opacity-60">
Ответы — на следующем слайде. Сначала попробуй сам 🙂
</div>

<!--
Дать 30 секунд на размышление. Можно отвечать хором.
-->

---

# Ответы

<div class="mt-4 space-y-4 text-left text-sm">

<div class="p-5 rounded-xl bg-blue-50">
<b>1.</b> Нет. Рамка — это прямоугольник вокруг страны,
внутри него много «пустого» места. Площадь надо считать по самому полигону.
</div>

<div class="p-5 rounded-xl bg-green-50">
<b>2.</b> Увеличивается. Восток — это плюс к долготе,
запад — минус.
</div>

<div class="p-5 rounded-xl bg-amber-50">
<b>3.</b> Потому что Земля — шар. Один градус <b>долготы</b>
у экватора — 111 км, а у полюса — почти ноль
(а градус широты всегда ≈ 111 км).
Вычитать координаты можно только на маленьком плоском участке.
</div>

</div>

<div class="mt-6 text-sm opacity-70">
Ещё вопрос: чем <code>geod.inv</code> отличается от <code>geod.fwd</code>?<br/>
<b>inv</b> — две точки → расстояние. <b>fwd</b> — точка, курс и расстояние → новая точка.
</div>

<!--
Если ответы не сошлись — не страшно: вернуться к слайдам про рамку и градусы.
-->

---

# Словарик

<div class="mt-4 grid grid-cols-2 gap-4 text-left text-sm">

<div class="p-4 rounded-xl bg-blue-50">
<b>Шейп-файл</b><br/>
Коробка из <code>.shp</code>, <code>.shx</code>,
<code>.dbf</code>, <code>.prj</code>.
</div>

<div class="p-4 rounded-xl bg-green-50">
<b>Полигон</b><br/>
Замкнутая фигура: страна, озеро, город.
</div>

<div class="p-4 rounded-xl bg-amber-50">
<b>Envelope</b><br/>
Прямоугольная рамка вокруг фигуры.
</div>

<div class="p-4 rounded-xl bg-purple-50">
<b>WKT</b><br/>
Фигура, записанная буквами.
</div>

<div class="p-4 rounded-xl bg-pink-50">
<b>Проекция</b><br/>
Способ записать место в метрах или градусах.
</div>

<div class="p-4 rounded-xl bg-orange-50">
<b>Датум</b><br/>
Договорённость о форме Земли и нулевой точке.
</div>

<div class="p-4 rounded-xl bg-teal-50">
<b>Буфер</b><br/>
«Надутая» фигура на заданное расстояние.
</div>

<div class="p-4 rounded-xl bg-gray-100">
<b>Растр</b><br/>
Мозаика клеток, у каждой — число.
</div>

</div>

<!--
Словарик можно распечатать и держать перед глазами.
-->

---

# Попробуй сам

<div class="grid grid-cols-2 gap-6 mt-2">

<div>

```bash
cd "Chapter 05/Windows"

# нужен файл TM_WORLD_BORDERS-0.3.shp
# (он лежит в GDAL/.../Chapter 03)

python3 calcBoundingBoxes.py

python3 calcCommonBorder.py

python3 calcBorderLength.py \
    TM_WORLD_BORDERS-0.3.shp
```

</div>

<div class="text-sm">

<div class="p-4 rounded-xl bg-amber-50 mb-3">
<b>Порядок важен!</b><br/>
Скрипты ищут файлы <b>рядом с собой</b>,
поэтому запускай их из папки с данными.
</div>

<div class="p-4 rounded-xl bg-blue-50">
<b>Показать презентацию:</b>

```bash
npx @slidev/cli geo_toolbox.md
```

<div class="text-xs opacity-70 mt-1">из папки Chapter 05</div>
</div>

<div class="mt-3 text-sm opacity-70">
Остальные скрипты ждут своих данных:
<code>roads/</code>, <code>miami/</code>, <code>l10g</code>,
<code>CA_Features_XXXX.txt</code>.
</div>

</div>

</div>

<!--
Если данных нет — скрипты упадут. Это нормально: сначала положи файл рядом.
Для шейп-файла нужны все четыре части.
-->

---

# Домашнее задание

<div class="mt-4 grid grid-cols-2 gap-5 text-left text-base">

<div class="p-5 rounded-xl bg-blue-50">
<b>1. Рамка</b><br/>
Нарисуй на бумаге контур своего района
и обведи его прямоугольником.
Насколько рамка больше?
</div>

<div class="p-5 rounded-xl bg-green-50">
<b>2. Длина</b><br/>
Найди на карте свой дом и школу.
Сколько шагов между ними?
А сколько это в километрах?
</div>

<div class="p-5 rounded-xl bg-amber-50">
<b>3. Компас</b><br/>
В какую сторону ты пойдёшь,
если выйдешь из дома и повернёшь
на 270°?
</div>

<div class="p-5 rounded-xl bg-purple-50">
<b>4. Без компьютера</b><br/>
Придумай, как измерить длину
извилистой реки на карте
с помощью нитки.
</div>

</div>

<div class="mt-6 text-lg">
Главное: карта — это не картинка, а <b>модель мира</b>,<br/>
с которой можно разговаривать числами.
</div>

<!--
Задание 4 — самый простой способ понять geodesic: нитка повторяет изгибы,
потом её распрямляют и измеряют линейкой.
-->

---

# Что запомнить

<div class="mt-6 grid grid-cols-2 gap-4 text-left text-sm">

<div class="p-4 rounded-xl bg-blue-50">📦 <b>Envelope</b> — рамка вокруг фигуры</div>
<div class="p-4 rounded-xl bg-green-50">✂️ <b>Intersection</b> — общая часть двух фигур</div>
<div class="p-4 rounded-xl bg-amber-50">📐 <b>Geod.inv</b> — расстояние по шарику Земли</div>
<div class="p-4 rounded-xl bg-pink-50">🧭 <b>Geod.fwd</b> — куда придёшь по компасу</div>
<div class="p-4 rounded-xl bg-purple-50">🔄 <b>Transform</b> — перевод координат</div>
<div class="p-4 rounded-xl bg-gray-100">🎈 <b>Buffer</b> — «надуть» фигуру на расстояние</div>
<div class="p-4 rounded-xl bg-teal-50">🏔️ <b>ReadRaster</b> — прочитать клетки растра</div>
<div class="p-4 rounded-xl bg-orange-50">🔁 <b>Read → count → show</b> — общий рецепт</div>

</div>

<div class="mt-8 text-xl">
Карту можно <b>измерять</b>: у стран есть рамки,<br/>
у границ — длина, у городов — окрестности.
</div>

<div class="mt-4 text-lg opacity-70">
А теперь вопрос: сколько километров границы у твоего района? 🤔
</div>

<!--
Финальный вопрос — на обсуждение. Хороший ответ: найти границу района,
разбить её на кусочки и сложить расстояния — как calcBorderLength.
-->

---
layout: center
class: text-center
---

# Карта — это конструктор

<div class="mt-6 text-xl">
Девять инструментов, один рецепт и много вопросов,
на которые можно ответить.
</div>

<div class="mt-10 text-5xl">🗺️</div>

<div class="mt-8 text-sm opacity-60">
По материалам главы 05 книги «Python Geospatial Development», 3-е издание.<br/>
Все числа на слайдах проверены на настоящих данных —<br/>
запуском скриптов или теми же библиотеками.<br/>
Там, где данных в архиве нет, это отмечено.
</div>

<div class="mt-6 text-sm opacity-40">
А теперь иди спрашивать карту. Она умеет отвечать. 🙂
</div>
