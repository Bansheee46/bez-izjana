# Уборка «Без Изъяна» — клининг в Набережных Челнах

**Чёрный фон, неоново-мятный акцент, смелая типографика и 3D-обезьянка со шваброй — сайт клининговой компании, который запоминается с первого экрана.**

[![Live Demo](https://img.shields.io/badge/Открыть_сайт-bansheee46.github.io%2Fbez--izjana-000000?style=for-the-badge&logo=githubpages&logoColor=white)](https://bansheee46.github.io/bez-izjana/)
[![Three.js](https://img.shields.io/badge/Three.js-GLTF_·_Draco-000000?style=flat-square&logo=threedotjs&logoColor=white)](index.html)
[![HTML](https://img.shields.io/badge/HTML5-e34f26?style=flat-square&logo=html5&logoColor=white)](index.html)

<img src="docs/preview.jpg" alt="Уборка Без Изъяна — герой с 3D-обезьянкой" width="100%" />

## О проекте

Лендинг для реальной клининговой компании **«Уборка Без Изъяна»** (Набережные Челны): от доставки инвентаря до финального блеска, 24/7 без выходных.

- **Hero с 3D** — глянцевая обезьянка со шваброй в кольце, `monkey.glb` + Draco-декодер, плавное покачивание и реакция на курсор.
- **Неоновая типографика** — крупный заголовок «Искусство безупречной чистоты» в белом и мятном.
- **Секции** — «О нас», «Услуги и цены», «Как мы работаем» (алгоритм работы), форма заявки.
- **Контакты** — телефон `+7 960 046-64-90`, кнопка «Заказать аудит».
- **Адаптив** — отдельные брейкпоинты для планшетов и телефонов.

<table>
<tr>
<td width="50%"><img src="docs/preview-2.jpg" alt="Секции сайта" /></td>
<td align="center" valign="middle"><sub>Помимо первого экрана: блок о компании, услуги, алгоритм работы и форма обратной связи.</sub></td>
</tr>
</table>

## Технологии

| Слой | Технологии |
|------|------------|
| 3D | Three.js, GLTFLoader, DRACOLoader (`monkey.glb`, `draco/`) |
| Фронтенд | Vanilla HTML / CSS / JS, CSS-анимации, IntersectionObserver |
| Деплой | Статический сайт (`.htaccess` с MIME-типами для `.glb` / `.wasm`) |

## Запуск

```bash
git clone https://github.com/Bansheee46/bez-izjana.git
cd bez-izjana
python3 -m http.server 8000
# открой http://localhost:8000
```

## Структура

```
.
├── index.html          # лендинг: разметка, стили, сцена и логика
├── monkey.glb          # 3D-модель обезьянки
├── draco/              # декодеры для сжатой геометрии
├── docs/               # превью для README
└── .htaccess           # MIME-типы для GLB и WASM
```

## Известные особенности

- На очень узких экранах (~390px) возможен небольшой горизонтальный скролл — стоит поправить контейнер hero.
- Для корректной загрузки Draco и `.glb` лучше использовать локальный сервер, а не `file://`.

---

Сделано в студии **Bansheebbyy**
