# BTC/USD Price Level Plugin

Пример реализации интерактивных ценовых уровней (горизонтальных линий) поверх свечного графика на базе [Lightweight Charts v5](https://tradingview.github.io/lightweight-charts/).

## Демо

Откройте `index.html` в браузере — никакого сервера и сборки не требуется. Для работы нужен интернет: библиотека загружается с CDN.

```bash
open index.html   # macOS
# или просто перетащите файл в браузер
```

## Возможности

| Действие | Как |
|----------|-----|
| Добавить уровень | Навести мышь на шкалу цены → кликнуть кнопку `⊕` |
| Превью уровня | Пунктирная линия появляется при наведении на шкалу |
| Переместить линию | Зажать и потянуть вверх/вниз (`ns-resize`) |
| Удалить линию | Кликнуть красную кнопку `✕` в конце линии |
| Цена во время драга | Метка на шкале обновляется в реальном времени |

## Стек

| Библиотека | Версия |
|------------|--------|
| [Lightweight Charts](https://github.com/tradingview/lightweight-charts) | v5.2.0 (CDN) |
| JavaScript | Vanilla ES2020, без бандлера |

## Архитектура

### PriceLevelPlugin

Плагин реализует три интерфейса Lightweight Charts в одном классе и подключается к серии одной строкой:

```js
series.attachPrimitive(new PriceLevelPlugin());
```

```
ISeriesPrimitive          — attached() / detached() / paneViews()
ISeriesPrimitivePaneView  — renderer() / zOrder()
ISeriesPrimitivePaneRenderer — draw(target)
```

Публичный API:

```js
plugin.addLine(price)        // добавить уровень
plugin.removeLine(id)        // удалить по id
plugin.updateLine(id, price) // переместить (вызывается во время драга)
plugin.setPreview(price)     // показать/скрыть превью-линию
plugin.hitTest(x, y)         // для курсора — вызывается движком автоматически
```

### PriceLevelButton

Отдельный DOM-оверлей (`.price-level-btn`) поверх контейнера графика. Следит за мышью над шкалой цены и передаёт клик в `plugin.addLine()`.

### Нюансы реализации

**`useBitmapCoordinateSpace` для чёткости на Retina** — все Canvas-операции выполняются в физических пикселях с учётом `devicePixelRatio`, поэтому линии выглядят резко на экранах с высокой плотностью.

**Capture-фаза `mousedown`** — обработчик добавлен с флагом `{ capture: true }`. Вызов `e.stopPropagation()` блокирует встроенный механизм панорамирования графика, иначе драг линии и пан конфликтовали бы.

**`getBoundingClientRect` вместо `e.offsetX/Y`** — при попадании курсора на дочерний DOM-элемент (кнопку `⊕`) `offsetX/Y` становятся относительными к нему, а не к контейнеру. `getBoundingClientRect` всегда даёт корректные координаты.

**Hit-тест в CSS-пикселях** — `_hitTest(x, y)` работает в логических (CSS) координатах, кешируя ширину pane из `mediaSize` в `draw()`. Кнопка удаления проверяется первой — у неё приоритет над зоной драга.

## Кастомизация

| Что | Где |
|-----|-----|
| Цвет линий | `ctx.strokeStyle` в `PriceLevelPlugin.draw()` |
| Зона захвата драга | константа `8` (px) в `_hitTest()` |
| Стиль кнопки `⊕` | CSS `.price-level-btn` |
| Формат цены | функция `formatPrice()` |
| Количество свечей | аргумент `generateCandlestickData(count)` |

## Лицензия

MIT
