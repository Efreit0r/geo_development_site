---
theme: default
title: "Дом для карт: ShapeEditor, модели и админка"
info: |
  Разбор проекта ShapeEditor из Chapter 11 книги «Python Geospatial Development».
  Django, PostGIS, модели шейп-файлов и админка — простыми словами.
layout: cover
class: text-center
transition: slide-left
mdc: true
---

# 🏗️ Дом для карт

## ShapeEditor: склад, модели и админка

<div class="mt-10 text-xl opacity-80">
Глава 11 · Django · PostGIS · админка
</div>

<div class="mt-10 text-sm opacity-60">
Понятно и без подготовки — даже если тебе 8 лет
</div>

<!--
Задача: показать фундамент ShapeEditor — базу и админку.
Загрузка и редактирование появятся в главе 12.
-->

---
layout: center
class: text-center
---

# Что такое ShapeEditor?

<div class="mt-6 text-lg">
Веб-приложение для шейп-файлов:<br/>
загрузить, посмотреть, отредактировать, выгрузить.
</div>

<div class="mt-8 grid grid-cols-4 gap-3 text-left text-sm">

<div class="p-3 rounded-xl bg-blue-50">
<div class="text-3xl">📤</div>
<b>Загрузить</b>
</div>

<div class="p-3 rounded-xl bg-green-50">
<div class="text-3xl">👀</div>
<b>Посмотреть</b>
</div>

<div class="p-3 rounded-xl bg-amber-50">
<div class="text-3xl">✏️</div>
<b>Изменить</b>
</div>

<div class="p-3 rounded-xl bg-purple-50">
<div class="text-3xl">📥</div>
<b>Выгрузить</b>
</div>

</div>

<div class="mt-8 text-base">
В главе 11 — только <b>фундамент</b>: база и служебная админка.<br/>
Кнопки загрузки и редактор появятся в главе 12.
</div>

<!--
Не обещать готовый редактор. В главе 11 есть только скелет.
-->

---

# Что уже есть в главе 11

<div class="mt-5 grid grid-cols-2 gap-4 text-left text-sm">

<div class="p-4 rounded-xl bg-blue-50">
<div class="text-3xl">🐍</div>
<b>Django-проект</b><br/>
<code>shapeEditor</code> + приложение <code>shared</code>.
</div>

<div class="p-4 rounded-xl bg-green-50">
<div class="text-3xl">🗄️</div>
<b>PostGIS</b><br/>
База, которая понимает формы.
</div>

<div class="p-4 rounded-xl bg-amber-50">
<div class="text-3xl">🧱</div>
<b>Четыре модели</b><br/>
Shapefile, Attribute, Feature, AttributeValue.
</div>

<div class="p-4 rounded-xl bg-purple-50">
<div class="text-3xl">🔐</div>
<b>Админка</b><br/>
Служебный вход для просмотра и ввода данных.
</div>

</div>

<div class="mt-5 p-4 rounded-xl bg-gray-50 text-sm">
Пока нет публичных страниц, загрузки файлов и редактирования геометрии.
Это <b>скелет</b>, а не готовое приложение.
</div>

<!--
Четыре вещи: проект, база, модели, админка.
-->

---

# Большая картина

<div class="mt-4 max-w-2xl mx-auto text-center text-sm">

<div class="p-3 rounded-xl bg-blue-50">
🌐 <b>Браузер</b><br/>
<span class="opacity-70">админка Django</span>
</div>

<div class="text-2xl">↓</div>

<div class="p-3 rounded-xl bg-green-50">
🐍 <b>Django + GeoDjango</b><br/>
<span class="opacity-70">модели и формы</span>
</div>

<div class="text-2xl">↓</div>

<div class="p-3 rounded-xl bg-purple-50">
🗄️ <b>PostGIS</b><br/>
<span class="opacity-70">таблицы с геометрией</span>
</div>

<div class="text-2xl">↓</div>

<div class="p-3 rounded-xl bg-amber-50">
📦 <b>Данные шейп-файла</b><br/>
<span class="opacity-70">фигуры + атрибуты</span>
</div>

</div>

<div class="mt-3 text-sm opacity-70">
В главе 11 данные вводятся через админку вручную. В главе 12 появится импорт из файла.
</div>

<!--
Пока нет загрузки файла: админка — единственный путь внутрь.
-->

---
layout: section
---

# 🏠 Часть 1. Проект

## Django: дом и комната

---

# Проект и приложение

<div class="mt-4 grid grid-cols-2 gap-6 text-sm">

<div class="p-5 rounded-xl bg-blue-50">
<div class="text-3xl">🏠</div>
<b>Проект <code>shapeEditor</code></b><br/>
Весь сайт: настройки,<br/>
маршруты, запуск.
</div>

<div class="p-5 rounded-xl bg-green-50">
<div class="text-3xl">🚪</div>
<b>Приложение <code>shared</code></b><br/>
Общие модели,<br/>
которые используют другие приложения.
</div>

</div>

<div class="mt-5 p-4 rounded-xl bg-gray-50 text-sm">

```
shapeEditor/
  manage.py
  shapeEditor/      ← проект: settings, urls, wsgi
  shared/           ← приложение: models, admin, migrations
```

</div>

<div class="mt-3 text-sm">
Проект — <b>дом</b>. Приложение — <b>комната</b>. В главе 12 появится ещё одна комната — <code>shapefiles</code>.
</div>

<!--
shared названо так, потому что модели будут общими для будущих приложений.
-->

---

# settings.py — инструкция

<div class="mt-3 grid grid-cols-2 gap-4 text-sm">

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
<b><code>INSTALLED_APPS</code></b><br/>
admin, auth, gis,<br/>
<code>shapeEditor.shared</code>.
</div>

<div class="p-3 rounded-xl bg-green-50">
<b><code>django.contrib.gis</code></b><br/>
Геоданные и карты.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b><code>ROOT_URLCONF</code></b><br/>
<code>shapeEditor.urls</code>.
</div>

</div>

<div class="space-y-2">

<div class="p-3 rounded-xl bg-purple-50">
<b><code>DATABASES</code></b><br/>
PostGIS: <code>shapeeditor</code> /<br/>
<code>shapeeditor</code> / <code>test</code>.
</div>

<div class="p-3 rounded-xl bg-pink-50">
<b><code>DEBUG = True</code></b><br/>
Подробные ошибки для учёбы.
</div>

<div class="p-3 rounded-xl bg-red-50">
<b><code>SECRET_KEY</code> в файле</b><br/>
Только для учебного примера.
</div>

</div>

</div>

<div class="mt-3 text-xs opacity-70">
CSRF-защита в книге закомментирована. Для настоящего сайта так нельзя.
</div>

<!--
settings.py — инструкция к дому: какие комнаты, где база, где шаблоны.
-->

---

# manage.py — пульт

<div class="mt-4 grid grid-cols-2 gap-6 text-sm">

<div>

```bash
python3 manage.py migrate
python3 manage.py createsuperuser
python3 manage.py runserver
```

</div>

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
<b><code>migrate</code></b><br/>
Создаёт таблицы в PostGIS.
</div>

<div class="p-3 rounded-xl bg-green-50">
<b><code>createsuperuser</code></b><br/>
Создаёт логин для админки.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b><code>runserver</code></b><br/>
Запускает учебный сервер<br/>
на <code>127.0.0.1:8000</code>.
</div>

</div>

</div>

<div class="mt-3 p-3 rounded-xl bg-gray-50 text-sm">
Внутри <code>manage.py</code> ставит <code>DJANGO_SETTINGS_MODULE=shapeEditor.settings</code>
и передаёт команду Django.
</div>

<!--
manage.py — как пульт: migrate, createsuperuser, runserver.
-->

---

# urls.py — только админка

<div class="mt-4 grid grid-cols-2 gap-6 text-sm">

<div>

```python
from django.conf.urls import include, url
from django.contrib import admin

urlpatterns = [
    url(r'^admin/', include(admin.site.urls)),
]
```

</div>

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
<b>Один маршрут:</b><br/>
<code>/admin/</code>.
</div>

<div class="p-3 rounded-xl bg-green-50">
Публичных страниц<br/>
в главе 11 нет.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b><code>url()</code></b> и<br/>
<code>include(admin.site.urls)</code><br/>
— старый API Django.
</div>

</div>

</div>

<div class="mt-3 text-sm">
В главе 12 здесь появятся маршруты для списка, импорта и экспорта шейп-файлов.
</div>

<!--
Пока весь сайт — это служебная дверь /admin/.
-->

---

# Зачем PostGIS?

<div class="mt-5 grid grid-cols-3 gap-4 text-sm text-left">

<div class="p-4 rounded-xl bg-blue-50">
<div class="text-3xl">🌍</div>
<b>Формы</b><br/>
Точки, линии,<br/>
полигоны.
</div>

<div class="p-4 rounded-xl bg-green-50">
<div class="text-3xl">🗄️</div>
<b>База</b><br/>
PostgreSQL хранит<br/>
строки и таблицы.
</div>

<div class="p-4 rounded-xl bg-amber-50">
<div class="text-3xl">🔎</div>
<b>Пространственные запросы</b><br/>
«что рядом»,<br/>
«что пересекается».
</div>

</div>

<div class="mt-6 text-lg">
PostGIS = PostgreSQL + понимание геометрии.
</div>

<div class="mt-3 p-4 rounded-xl bg-gray-50 text-sm">
Без PostGIS поле <code>PointField</code> некуда сохранить:
обычная база не знает, что такое форма.
</div>

<!--
PostGIS — не отдельная программа, а расширение PostgreSQL.
-->

---
layout: section
---

# 🧱 Часть 2. Модели

## Четыре таблицы для шейп-файла

---

# Четыре модели

<div class="mt-4 grid grid-cols-2 gap-4 text-sm">

<div class="p-4 rounded-xl bg-blue-50">
<div class="text-3xl">📦</div>
<b>Shapefile</b><br/>
Один загруженный файл:<br/>
имя, система координат, тип.
</div>

<div class="p-4 rounded-xl bg-green-50">
<div class="text-3xl">🏷️</div>
<b>Attribute</b><br/>
Описание поля:<br/>
имя, тип, ширина.
</div>

<div class="p-4 rounded-xl bg-amber-50">
<div class="text-3xl">📍</div>
<b>Feature</b><br/>
Одна фигура:<br/>
точка, линия или полигон.
</div>

<div class="p-4 rounded-xl bg-purple-50">
<div class="text-3xl">📝</div>
<b>AttributeValue</b><br/>
Одно значение<br/>
для одной фигуры.
</div>

</div>

<div class="mt-4 p-4 rounded-xl bg-gray-50 text-sm">
Четыре модели — четыре вопроса: <b>какой файл</b>, <b>какие поля</b>,
<b>какие фигуры</b>, <b>какие значения</b>.
</div>

<!--
Не путать Attribute (описание поля) и AttributeValue (само значение).
-->

---

# Shapefile — коробка с картой

<div class="mt-3 grid grid-cols-2 gap-6 text-sm">

<div>

```python
class Shapefile(models.Model):
    filename  = models.CharField(max_length=255)
    srs_wkt   = models.CharField(max_length=255)
    geom_type = models.CharField(max_length=50)
```

</div>

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
<b><code>filename</code></b><br/>
Имя файла: <code>roads.shp</code>.
</div>

<div class="p-3 rounded-xl bg-green-50">
<b><code>srs_wkt</code></b><br/>
Система координат текстом (WKT).
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b><code>geom_type</code></b><br/>
Что внутри: Point, LineString,<br/>
Polygon…
</div>

</div>

</div>

<div class="mt-3 p-4 rounded-xl bg-gray-50 text-sm">
Одна строка = один шейп-файл. В миграции <code>0001</code> было ещё поле
<code>encoding</code>, но миграция <code>0002</code> его убрала.
</div>

<!--
В шейп-файле один тип геометрии. geom_type это фиксирует.
-->

---

# Attribute — описание поля

<div class="mt-3 grid grid-cols-2 gap-6 text-sm">

<div>

```python
class Attribute(models.Model):
    shapefile = models.ForeignKey(Shapefile)
    name      = models.CharField(max_length=255)
    type      = models.IntegerField()
    width     = models.IntegerField()
    precision = models.IntegerField()
```

</div>

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
<b><code>shapefile</code></b><br/>
К какому файлу относится поле.
</div>

<div class="p-3 rounded-xl bg-green-50">
<b><code>name</code></b><br/>
Например, <code>name</code> или <code>length</code>.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b><code>type</code></b><br/>
Код типа поля (как в DBF).
</div>

<div class="p-3 rounded-xl bg-purple-50">
<b><code>width</code>, <code>precision</code></b><br/>
Размер и точность числа.
</div>

</div>

</div>

<div class="mt-3 text-sm">
Attribute — это <b>заголовок столбца</b>, а не сами значения.
</div>

<!--
Как шапка таблицы: имя поля, тип, ширина.
-->

---

# Feature — одна фигура

<div class="mt-3 grid grid-cols-2 gap-6 text-sm">

<div>

```python
class Feature(models.Model):
    shapefile = models.ForeignKey(Shapefile)
    geom_point = models.PointField(srid=4326, ...)
    geom_multipoint = models.MultiPointField(...)
    geom_multilinestring = models.MultiLineStringField(...)
    geom_multipolygon = models.MultiPolygonField(...)
    geom_geometrycollection = \
        models.GeometryCollectionField(...)

    objects = models.GeoManager()
```

</div>

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
<b>Одна строка = одна фигура</b><br/>
точка, линия или полигон.
</div>

<div class="p-3 rounded-xl bg-green-50">
<b>Пять геометрических полей</b><br/>
но заполнено только <b>одно</b>.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b><code>srid=4326</code></b><br/>
WGS84: широта и долгота.
</div>

<div class="p-3 rounded-xl bg-red-50">
<b><code>GeoManager</code></b><br/>
Старый менеджер Django; в новых<br/>
версиях его уже нет.
</div>

</div>

</div>

<div class="mt-2 text-sm">
Пять коробочек — потому что шейп-файл может хранить разные типы фигур.
</div>

<!--
Не пять фигур в одной строке, а пять возможных «полок» для одной фигуры.
-->

---

# AttributeValue — карточка значения

<div class="mt-3 grid grid-cols-2 gap-6 text-sm">

<div>

```python
class AttributeValue(models.Model):
    feature   = models.ForeignKey(Feature)
    attribute = models.ForeignKey(Attribute)
    value     = models.CharField(max_length=255,
                                 blank=True, null=True)
```

</div>

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
<b><code>feature</code></b><br/>
Какая фигура.
</div>

<div class="p-3 rounded-xl bg-green-50">
<b><code>attribute</code></b><br/>
Какое поле.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b><code>value</code></b><br/>
Само значение, всегда текстом.
</div>

</div>

</div>

<div class="mt-3 p-4 rounded-xl bg-gray-50 text-sm">
Одна карточка = «у этой фигуры это поле равно вот такому значению».
</div>

<!--
Attribute — шапка, AttributeValue — клетка на пересечении фигуры и поля.
-->

---

# Как они связаны

<div class="mt-4 text-center">

<svg viewBox="0 0 620 260" class="w-full">
  <rect x="20" y="30" width="130" height="60" rx="10" fill="#e3f2fd"
        stroke="#1565c0" stroke-width="2"/>
  <text x="85" y="55" text-anchor="middle" style="font-size:12px">📦 Shapefile</text>
  <text x="85" y="74" text-anchor="middle" style="font-size:9px" fill="#555">файл</text>

  <rect x="240" y="20" width="130" height="55" rx="10" fill="#e8f5e9"
        stroke="#2e7d32" stroke-width="2"/>
  <text x="305" y="43" text-anchor="middle" style="font-size:12px">🏷️ Attribute</text>
  <text x="305" y="62" text-anchor="middle" style="font-size:9px" fill="#555">поле</text>

  <rect x="240" y="150" width="130" height="55" rx="10" fill="#fff8e1"
        stroke="#ef6c00" stroke-width="2"/>
  <text x="305" y="173" text-anchor="middle" style="font-size:12px">📍 Feature</text>
  <text x="305" y="192" text-anchor="middle" style="font-size:9px" fill="#555">фигура</text>

  <rect x="450" y="85" width="150" height="60" rx="10" fill="#f3e5f5"
        stroke="#6a1b9a" stroke-width="2"/>
  <text x="525" y="108" text-anchor="middle" style="font-size:12px">📝 AttributeValue</text>
  <text x="525" y="127" text-anchor="middle" style="font-size:9px" fill="#555">значение</text>

  <path d="M150 55 H240" stroke="#555" stroke-width="2"/>
  <text x="195" y="46" text-anchor="middle" style="font-size:9px" fill="#555">1 : N</text>
  <path d="M150 75 V175 H240" stroke="#555" stroke-width="2" fill="none"/>
  <text x="195" y="190" text-anchor="middle" style="font-size:9px" fill="#555">1 : N</text>
  <path d="M370 175 H525 V145" stroke="#555" stroke-width="2" fill="none"/>
  <text x="450" y="190" text-anchor="middle" style="font-size:9px" fill="#555">1 : N</text>
  <path d="M370 45 H525 V85" stroke="#555" stroke-width="2" fill="none"/>
  <text x="450" y="38" text-anchor="middle" style="font-size:9px" fill="#555">N : 1</text>
</svg>

</div>

<div class="mt-2 grid grid-cols-3 gap-2 text-center text-xs">
<div class="p-2 rounded bg-blue-50">У файла много полей и фигур</div>
<div class="p-2 rounded bg-green-50">У фигуры много значений</div>
<div class="p-2 rounded bg-amber-50">У поля много значений</div>
</div>

<!--
AttributeValue — мостик между фигурой и полем, с самим значением внутри.
-->

---

# Пример: roads.shp

<div class="mt-3 grid grid-cols-2 gap-4 text-sm">

<div>

<div class="p-3 rounded-xl bg-blue-50">
<b>Shapefile</b><br/>
<code>roads.shp</code>, тип LineString
</div>

<div class="p-3 rounded-xl bg-green-50 mt-2">
<b>Attribute</b><br/>
<code>name</code> (текст)<br/>
<code>length</code> (число)
</div>

</div>

<div>

<div class="p-3 rounded-xl bg-amber-50">
<b>Feature 1</b><br/>
линия (дорога)
</div>

<div class="p-3 rounded-xl bg-purple-50 mt-2">
<b>AttributeValue</b><br/>
<code>Feature 1 + name = "Main St"</code><br/>
<code>Feature 1 + length = "12.5"</code>
</div>

</div>

</div>

<div class="mt-5 text-center text-lg">
Одна фигура — много карточек.<br/>
Одно поле — много карточек.
</div>

<div class="mt-3 text-sm opacity-70">
Число <code>12.5</code> хранится текстом, а потом переводится по типу поля.
</div>

<!--
Конкретный пример помогает понять EAV: фигура × поле = значение.
-->

---

# Почему не обычная таблица?

<div class="mt-5 grid grid-cols-2 gap-6 text-sm">

<div class="p-5 rounded-xl bg-red-50">
<b>Обычная таблица</b><br/>
Колонки фиксированы:<br/>
<code>name</code>, <code>length</code>, <code>type</code>…<br/>
А у другого шейп-файла поля другие.
</div>

<div class="p-5 rounded-xl bg-green-50">
<b>Модель EAV</b><br/>
Каждое значение — отдельная строка.<br/>
Можно хранить любые поля<br/>
без изменения таблицы.
</div>

</div>

<div class="mt-6 text-lg">
EAV = <b>Entity · Attribute · Value</b><br/>
«объект · поле · значение».
</div>

<div class="mt-3 text-sm opacity-70">
Гибко, но строк становится много. Это плата за универсальность.
</div>

<!--
EAV — как картотека: на каждое поле своя карточка.
-->

---

# Пять геометрических полей

<div class="mt-4 grid grid-cols-2 gap-3 text-sm">

<div class="p-3 rounded-xl bg-blue-50">
<b>PointField</b><br/>
Одна точка.
</div>

<div class="p-3 rounded-xl bg-green-50">
<b>MultiPointField</b><br/>
Много точек.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b>MultiLineStringField</b><br/>
Много линий.
</div>

<div class="p-3 rounded-xl bg-purple-50">
<b>MultiPolygonField</b><br/>
Много полигонов.
</div>

<div class="p-3 rounded-xl bg-pink-50">
<b>GeometryCollectionField</b><br/>
Смесь разных фигур.
</div>

<div class="p-3 rounded-xl bg-gray-100">
<b>Только одно поле</b><br/>
заполняется у конкретной фигуры.
</div>

</div>

<div class="mt-4 text-sm">
Все поля <code>blank=True, null=True</code> — поэтому пустые места разрешены.
</div>

<!--
Пять полок, но фигура лежит только на одной.
-->

---
layout: section
---

# 🔐 Часть 3. Админка

## Служебный вход в базу

---

# admin.py — регистрация моделей

<div class="mt-3 grid grid-cols-2 gap-6 text-sm">

<div>

```python
from django.contrib.gis import admin
from shapeEditor.shared.models import *

admin.site.register(Shapefile, admin.ModelAdmin)
admin.site.register(Feature, admin.GeoModelAdmin)
admin.site.register(Attribute, admin.ModelAdmin)
admin.site.register(AttributeValue, admin.ModelAdmin)
```

</div>

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
<b><code>admin.site.register</code></b><br/>
Показывает модель в админке.
</div>

<div class="p-3 rounded-xl bg-green-50">
<b><code>GeoModelAdmin</code></b><br/>
Для Feature: форма с картой.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b><code>ModelAdmin</code></b><br/>
Обычная таблица и форма.
</div>

<div class="p-3 rounded-xl bg-purple-50">
<b><code>admin.site.urls</code></b><br/>
Даёт адрес <code>/admin/</code>.
</div>

</div>

</div>

<div class="mt-2 text-sm">
Админка — не для пользователей, а для разработчика и служебного ввода.
</div>

<!--
GeoModelAdmin добавляет карту к форме Feature.
-->

---

# Как открыть админку

<div class="mt-4 grid grid-cols-2 gap-6 text-sm">

<div>

```bash
cd "Chapter 11/shapeEditor"
python3 manage.py migrate
python3 manage.py createsuperuser
python3 manage.py runserver
```

</div>

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
Открой <code>http://127.0.0.1:8000/admin/</code>.
</div>

<div class="p-3 rounded-xl bg-green-50">
Войди логином<br/>
из <code>createsuperuser</code>.
</div>

<div class="p-3 rounded-xl bg-amber-50">
Добавь Shapefile, Attribute,<br/>
Feature и AttributeValue.
</div>

<div class="p-3 rounded-xl bg-red-50">
<b>Django здесь не установлен.</b><br/>
Код старый; запуск потребует<br/>
установки и PostGIS.
</div>

</div>

</div>

<div class="mt-3 text-sm opacity-70">
Пока это единственный интерфейс. Красивых страниц и загрузки файлов ещё нет.
</div>

<!--
Админка — служебная дверь, а не парадный вход.
-->

---

# Migrations — инструкция по сборке

<div class="mt-3 grid grid-cols-2 gap-6 text-sm">

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
<b><code>0001_initial.py</code></b><br/>
Создаёт четыре таблицы.
</div>

<div class="p-3 rounded-xl bg-green-50">
<b><code>0002_remove_shapefile_encoding.py</code></b><br/>
Убирает поле <code>encoding</code><br/>
у Shapefile.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b><code>migrate</code></b><br/>
Применяет миграции по порядку.
</div>

</div>

<div class="p-4 rounded-xl bg-gray-50">
<b>Зачем вторая миграция?</b><br/>
Модель изменилась по ходу книги:<br/>
поле стало не нужно. Миграция<br/>
приводит базу в соответствие.
</div>

</div>

<div class="mt-4 p-3 rounded-xl bg-red-50 text-sm">
Не редактируй старые миграции вручную. Для новых изменений схемы
используй <code>makemigrations</code>.
</div>

<!--
Миграции — как инструкция по сборке: шаг 1, шаг 2.
-->

---

# Что нужно для запуска

<div class="mt-4 grid grid-cols-2 gap-4 text-sm">

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
<b>1. PostgreSQL + PostGIS</b><br/>
Сервер базы данных.
</div>

<div class="p-3 rounded-xl bg-green-50">
<b>2. База <code>shapeeditor</code></b><br/>
И пользователь <code>shapeeditor</code><br/>
с паролем <code>test</code>.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b>3. Расширение PostGIS</b><br/>
<code>CREATE EXTENSION postgis;</code>
</div>

</div>

<div class="space-y-2">

<div class="p-3 rounded-xl bg-purple-50">
<b>4. Django 1.8</b><br/>
Современный Django код<br/>
не примет без правок.
</div>

<div class="p-3 rounded-xl bg-pink-50">
<b>5. Миграции</b><br/>
<code>python3 manage.py migrate</code>
</div>

<div class="p-3 rounded-xl bg-red-50">
<b>6. Пользователь админки</b><br/>
<code>createsuperuser</code>
</div>

</div>

</div>

<div class="mt-3 text-sm opacity-70">
В этом архиве нет базы <code>shapeeditor</code> и роли <code>shapeeditor</code>.
Их нужно создать отдельно.
</div>

<!--
Без PostGIS migrate не создаст геометрические таблицы.
-->

---

# Что пока нельзя

<div class="mt-5 grid grid-cols-2 gap-4 text-sm text-left">

<div class="p-4 rounded-xl bg-red-50">
<div class="text-3xl">📤</div>
<b>Загрузить файл</b><br/>
В главе 11 нет формы загрузки.
</div>

<div class="p-4 rounded-xl bg-red-50">
<div class="text-3xl">🗺️</div>
<b>Редактировать на карте</b><br/>
Только админка, без своего редактора.
</div>

<div class="p-4 rounded-xl bg-red-50">
<div class="text-3xl">📥</div>
<b>Выгрузить shapefile</b><br/>
Появится в главе 12.
</div>

<div class="p-4 rounded-xl bg-red-50">
<div class="text-3xl">📋</div>
<b>Список файлов</b><br/>
Публичной страницы ещё нет.
</div>

</div>

<div class="mt-5 text-lg">
Глава 11 — <b>фундамент</b>. Глава 12 — <b>комнаты и двери</b>.
</div>

<!--
Не искать в главе 11 готовый редактор: его там нет.
-->

---
layout: section
---

# 🧰 Часть 4. Собираем

## Порядок запуска и ловушки

---

# Порядок запуска

<div class="mt-3 grid grid-cols-2 gap-4 text-sm">

<div class="space-y-2">

<div class="p-3 rounded-xl bg-blue-50">
<b>1.</b> Установи PostgreSQL + PostGIS.
</div>

<div class="p-3 rounded-xl bg-green-50">
<b>2.</b> Создай базу <code>shapeeditor</code><br/>
и роль <code>shapeeditor</code> / <code>test</code>.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b>3.</b> Включи расширение PostGIS.
</div>

<div class="p-3 rounded-xl bg-purple-50">
<b>4.</b> <code>python3 manage.py migrate</code>
</div>

</div>

<div class="space-y-2">

<div class="p-3 rounded-xl bg-pink-50">
<b>5.</b> <code>python3 manage.py createsuperuser</code>
</div>

<div class="p-3 rounded-xl bg-gray-50">
<b>6.</b> <code>python3 manage.py runserver</code>
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b>7.</b> Открой <code>/admin/</code><br/>
и войди.
</div>

<div class="p-3 rounded-xl bg-red-50">
Django 1.8 и старый код<br/>
потребуют совместимого окружения.
</div>

</div>

</div>

<!--
Порядок: база → миграции → пользователь → сервер → админка.
-->

---

# Ловушки главы 11

<div class="mt-2 grid grid-cols-2 gap-3 text-xs">

<div class="p-3 rounded-xl bg-red-50">
<b>1. Django 1.8.5</b><br/>
Очень старая версия;<br/>
современный Django не совместим.
</div>

<div class="p-3 rounded-xl bg-red-50">
<b>2. <code>GeoManager</code></b><br/>
Удалён в новых Django.
</div>

<div class="p-3 rounded-xl bg-red-50">
<b>3. <code>MIDDLEWARE_CLASSES</code></b><br/>
В новом Django — <code>MIDDLEWARE</code>.
</div>

<div class="p-3 rounded-xl bg-red-50">
<b>4. <code>url()</code> / <code>admin.site.urls</code></b><br/>
Устаревший API.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b>5. Пароль <code>test</code></b><br/>
И <code>SECRET_KEY</code> в файле —<br/>
только для учёбы.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b>6. Нужен PostGIS</b><br/>
Без него миграции<br/>
не создадут геометрию.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b>7. Нет базы/роли</b><br/>
<code>shapeeditor</code> нужно<br/>
создать заранее.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b>8. Только админка</b><br/>
Нет загрузки, списка,<br/>
редактора и экспорта.
</div>

<div class="p-3 rounded-xl bg-gray-100">
<b>9. Порт 8000</b><br/>
Совпадает с другими<br/>
примерами книги.
</div>

<div class="p-3 rounded-xl bg-gray-100">
<b>10. CSRF отключён</b><br/>
В настройках закомментирован;<br/>
для продакшна так нельзя.
</div>

</div>

<div class="mt-2 text-xs opacity-70">
Это учебный скелет из книги, а не готовый сервис.
</div>

<!--
10 ловушек — нормально для главы про каркас приложения.
-->

---

# Что запомнить

<div class="mt-5 grid grid-cols-2 gap-4 text-left text-sm">

<div class="p-4 rounded-xl bg-blue-50">🏠 <b>Проект</b> — дом, <b>приложение</b> — комната</div>
<div class="p-4 rounded-xl bg-green-50">🗄️ <b>PostGIS</b> хранит геометрию</div>
<div class="p-4 rounded-xl bg-amber-50">📦 <b>Shapefile</b> — один файл</div>
<div class="p-4 rounded-xl bg-pink-50">🏷️ <b>Attribute</b> — описание поля</div>
<div class="p-4 rounded-xl bg-purple-50">📍 <b>Feature</b> — одна фигура</div>
<div class="p-4 rounded-xl bg-teal-50">📝 <b>AttributeValue</b> — значение</div>
<div class="p-4 rounded-xl bg-orange-50">🔐 <b>Админка</b> — служебный вход</div>
<div class="p-4 rounded-xl bg-gray-100">🧱 <b>Миграции</b> строят таблицы</div>

</div>

<div class="mt-8 text-xl">
Четыре модели + PostGIS + админка = <b>фундамент ShapeEditor</b>.
</div>

<!--
Финальная формула: модели, база, админка.
-->

---

# Проверь себя

<div class="mt-4 space-y-3 text-left text-base">

<div class="p-4 rounded-xl bg-blue-50">
<b>1.</b> Чем <code>Attribute</code> отличается от <code>AttributeValue</code>?
</div>

<div class="p-4 rounded-xl bg-green-50">
<b>2.</b> Зачем у <code>Feature</code> пять геометрических полей,
если используется только одно?
</div>

<div class="p-4 rounded-xl bg-amber-50">
<b>3.</b> Почему для ShapeEditor нужен именно PostGIS, а не обычная база?
</div>

<div class="p-4 rounded-xl bg-purple-50">
<b>4.</b> Что появится в главе 12, чего нет в главе 11?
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
<b>1.</b> <code>Attribute</code> — <b>описание поля</b> (имя, тип, ширина).
<code>AttributeValue</code> — <b>само значение</b> для конкретной фигуры.
</div>

<div class="p-4 rounded-xl bg-green-50">
<b>2.</b> Шейп-файл может хранить разные типы фигур. Пять полей — пять
возможных «полок»; у конкретной фигуры заполнена только одна.
</div>

<div class="p-4 rounded-xl bg-amber-50">
<b>3.</b> Обычная база не понимает формы. PostGIS умеет хранить точки,
линии и полигоны и искать по ним.
</div>

<div class="p-4 rounded-xl bg-purple-50">
<b>4.</b> Приложение <code>shapefiles</code>: загрузку, список, импорт,
экспорт и страницы для пользователя.
</div>

</div>

<div class="mt-3 text-xs opacity-70">
Ещё вопрос: почему <code>AttributeValue.value</code> — текст?
Потому что в одном поле могут быть и числа, и строки.
</div>

<!--
Если ответы не сошлись — вернуться к слайдам про модели.
-->

---

# Словарик

<div class="mt-3 grid grid-cols-2 gap-3 text-left text-xs">

<div class="p-3 rounded-xl bg-blue-50">
<b>ShapeEditor</b><br/>
Учебный редактор шейп-файлов.
</div>

<div class="p-3 rounded-xl bg-green-50">
<b>PostGIS</b><br/>
PostgreSQL для геоданных.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b>Модель</b><br/>
Описание таблицы на Python.
</div>

<div class="p-3 rounded-xl bg-purple-50">
<b>Миграция</b><br/>
Инструкция изменить базу.
</div>

<div class="p-3 rounded-xl bg-pink-50">
<b>Shapefile</b><br/>
Один загруженный файл.
</div>

<div class="p-3 rounded-xl bg-orange-50">
<b>Attribute</b><br/>
Описание поля.
</div>

<div class="p-3 rounded-xl bg-teal-50">
<b>Feature</b><br/>
Одна фигура на карте.
</div>

<div class="p-3 rounded-xl bg-gray-100">
<b>AttributeValue</b><br/>
Значение поля у фигуры.
</div>

<div class="p-3 rounded-xl bg-blue-50">
<b>EAV</b><br/>
Объект · поле · значение.
</div>

<div class="p-3 rounded-xl bg-green-50">
<b>SRID 4326</b><br/>
WGS84: широта и долгота.
</div>

<div class="p-3 rounded-xl bg-amber-50">
<b>Админка</b><br/>
Служебный вход Django.
</div>

<div class="p-3 rounded-xl bg-purple-50">
<b>WSGI</b><br/>
Мост к боевому серверу.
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
<b>1. Нарисуй связи</b><br/>
Четыре прямоугольника:<br/>
Shapefile, Attribute, Feature, AttributeValue.<br/>
Проведи стрелки 1:N.
</div>

<div class="p-4 rounded-xl bg-green-50 mb-3">
<b>2. Придумай файл</b><br/>
Свой шейп-файл: имя, тип фигуры,<br/>
два поля.
</div>

<div class="p-4 rounded-xl bg-amber-50">
<b>3. Заполни карточки</b><br/>
Для одной фигуры напиши<br/>
два AttributeValue.
</div>

</div>

<div>

<div class="p-4 rounded-xl bg-gray-50 mb-3">
<b>Что проверить в коде:</b><br/>
• <code>models.py</code> — четыре класса;<br/>
• <code>admin.py</code> — четыре регистрации;<br/>
• <code>migrations/</code> — две миграции;<br/>
• <code>settings.py</code> — PostGIS.
</div>

<div class="p-4 rounded-xl bg-red-50 mb-3">
<b>Осторожно:</b> без PostGIS, Django и базы<br/>
проект не запустится. Это учебный архив.
</div>

<div class="p-4 rounded-xl bg-blue-50">
<b>Но схему можно проверить на бумаге:</b><br/>
четыре таблицы и стрелки.
</div>

</div>

</div>

<!--
Не обещать запуск «из коробки». Схему можно понять без компьютера.
-->

---

# Домашнее задание

<div class="mt-4 grid grid-cols-2 gap-4 text-left text-sm">

<div class="p-4 rounded-xl bg-blue-50">
<b>1. Четыре таблицы</b><br/>
Нарисуй модели и подпиши поля.<br/>
Где хранится геометрия?
</div>

<div class="p-4 rounded-xl bg-green-50">
<b>2. EAV</b><br/>
Придумай фигуру и два поля.<br/>
Сколько будет строк в AttributeValue?
</div>

<div class="p-4 rounded-xl bg-amber-50">
<b>3. Админка</b><br/>
Что можно делать через админку,<br/>
а чего в главе 11 нет?
</div>

<div class="p-4 rounded-xl bg-purple-50">
<b>4. Глава 12</b><br/>
Предскажи, какие страницы<br/>
добавятся дальше.
</div>

</div>

<div class="mt-6 text-lg">
Главное: сначала <b>модели и база</b>, потом <b>кнопки и карта</b>.
</div>

<!--
Задание 4 — мостик к главе 12.
-->

---
layout: center
class: text-center
---

# Дом для карт

<div class="mt-6 text-xl">
Четыре модели.<br/>
PostGIS.<br/>
Служебная админка.
</div>

<div class="mt-8 text-5xl">📦 → 🧱 → 🔐</div>

<div class="mt-8 text-sm opacity-60">
По материалам главы 11 книги «Python Geospatial Development», 3-е издание.<br/>
Django 1.8 и старый GeoDjango; в архиве нет Django, базы <code>shapeeditor</code><br/>
и роли <code>shapeeditor</code>. Это учебный скелет, а не готовое приложение.
</div>

<div class="mt-5 text-sm opacity-40">
А теперь придумай, какая комната появится в главе 12. 🙂
</div>

<!--
Закрыть вопросом: что нужно, чтобы загрузить настоящий шейп-файл?
-->
