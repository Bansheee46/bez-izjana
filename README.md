# Уборка «Без Изъяна» — клининг в Набережных Челнах

**Сайт клининговой компании: чёрный фон, неоново-мятный акцент, смелая типографика и 3D-обезьянка со шваброй на Three.js.**

[![Live Demo](https://img.shields.io/badge/Открыть_сайт-bansheee46.github.io%2Fbez--izjana-000000?style=for-the-badge&logo=githubpages&logoColor=white)](https://bansheee46.github.io/bez-izjana/)
[![Three.js](https://img.shields.io/badge/Three.js-GLTF_·_Draco-000000?style=flat-square&logo=threedotjs&logoColor=white)](index.html)
[![HTML](https://img.shields.io/badge/HTML5-e34f26?style=flat-square&logo=html5&logoColor=white)](index.html)
[![CSS](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](index.html)

<img src="docs/preview.jpg" alt="Уборка Без Изъяна — герой с 3D-обезьянкой" width="100%" />

## О проекте

Лендинг для клининговой компании **«Уборка Без Изъяна»** из Набережных Челнов: от доставки инвентаря до финального блеска, 24/7 без выходных.

- **Hero с 3D** — глянцевая обезьянка со шваброй в кольце: `monkey.glb` + Draco-декодер, плавное покачивание и реакция на курсор.
- **Неоновая типографика** — крупный заголовок «Искусство безупречной чистоты» в белом и мятном.
- **Секции** — «О нас», «Услуги и цены», «Как мы работаем», форма заявки.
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
| Фронтенд | HTML5, CSS3, Vanilla JavaScript, CSS-анимации, IntersectionObserver |
| Деплой | Статический сайт (`.htaccess` с MIME-типами для `.glb` и `.wasm`) |

## Структура

```
.
├── index.html          # лендинг: разметка, стили, сцена и логика
├── monkey.glb          # 3D-модель обезьянки
├── draco/              # декодеры для сжатой геометрии
├── docs/               # превью для README
└── .htaccess           # MIME-типы для GLB и WASM
```

## Статус

- Для загрузки Draco и `.glb` нужен HTTP-сервер — GitHub Pages подходит.
- На очень узких экранах (~390 px) возможен небольшой горизонтальный скролл в hero.

## Автор

Сделано в [**Bansheebbyy**](https://bansheee46.github.io/Bansheebbyy/) — digital-студия уютных интерфейсов · 2026  
[GitHub](https://github.com/Bansheee46) · [Все проекты](https://github.com/Bansheee46?tab=repositories)
