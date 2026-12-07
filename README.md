# Портфолио: карточки для Wildberries и Ozon

Владислав Изотов, дизайнер карточек товаров. Telegram [@Tarikff](https://t.me/Tarikff).

Сайт: https://kavotavochavo1-ctrl.github.io/Portfolio_ozon-wilberries/

Статический сайт без сборки: `index.html` + `style.css` + `img/`.

## Добавить карточку
1. Положить `img/cards/14-name.webp` (3:4, ширина 900).
2. Добавить строку в массив `works` в `index.html`:
   `['14-name', 'home', 'Название', 'WB', цена, старая_цена, рейтинг, отзывы, 'Что сделано в карточке'],`
   Категории: `tech`, `beauty`, `home`, `fashion`, `kids`. Площадка: `WB` или `Ozon`.

## Локально
```
python -m http.server 8765
```
Открыть http://localhost:8765 (звук и видео не работают при открытии файла напрямую).

## Публикация
GitHub Pages: Settings → Pages → Deploy from a branch → `main`, папка `/ (root)`.
