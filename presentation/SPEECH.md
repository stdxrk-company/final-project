# Речь для презентации (≈10–12 минут)

> Презентация: `presentation/presentation.pdf` — **9 слайдов**.
> На каждый слайд ~1 минуту. Текст совпадает со слайдами по порядку.
> Говоришь по-английски (верхний блок), русский рядом — для себя, чтобы понимать смысл.

---

## Слайд 1 — Титул (15 сек)

«Hello, my name is Samir. This is my final project for the Fundamentals of Web Development course —
a responsive landing page built with HTML and Sass.»

🔸 Всем привет, меня зовут Самир. Это мой финальный проект по основам веб-разработки —
адаптивная landing-страница на HTML и Sass.

---

## Слайд 2 — Дизайн: desktop и mobile (1 мин)

«Before the code, let me show the final result.

Here is the same page in two versions — on the left the desktop layout,
and on the right the mobile version.

On desktop the menu is shown in a row and the text is in two columns.
On mobile everything stacks into one column, and the menu is hidden behind a burger icon.
It's one and the same page — it just adapts to the screen size. Now let me show how it's built.»

🔸 Сначала покажу результат: одна и та же страница в двух видах — слева десктоп, справа мобилка.
На десктопе меню в ряд и текст в две колонки; на телефоне всё в одну колонку, меню скрыто в бургер.

---

## Слайд 3 — Введение и структура (1 мин)

«The task was to turn a provided design into a fully responsive page —
working on desktop and mobile from one codebase.

The project went through seven stages: setup, markup, styling, the mobile version,
animation, compiling Sass into CSS, and verification.

About the structure:
- `index.html` is the single page;
- `styles/` holds my Sass — `style.scss` for desktop and `mobile.scss` for media queries;
- `dist/` is the compiled CSS;
- `assets/` are the images.

`node_modules` is excluded with `.gitignore`, so it never goes into the repository.»

🔸 Задача — превратить дизайн в адаптивную страницу. Семь этапов. Папки: index.html — страница,
styles — Sass, dist — готовый CSS, assets — картинки. node_modules исключён через .gitignore.

---

## Слайд 4 — Семантика, BEM, кнопка и email (1 мин)

«For the markup I used semantic tags: `header`, `nav`, `main`, `article`, `section`, and `footer`.
The top menu is built with `nav`, `ul`, `li`, and `a`, and the headline is split with the `<br>` tag.

For naming classes I used the BEM methodology — block, element, modifier.
For example `nav` is the block, `nav__link` is an element, and `nav__link--active` is a modifier.
This keeps the CSS predictable and easy to read.

Two more details: the play button is an image wrapped in a link with an `aria-label`,
so it stays accessible, and the email is a `mailto:` link — clicking it opens the default mail application.»

🔸 Семантические теги. Меню на nav/ul/li/a, заголовок разбит <br>. BEM: блок-элемент-модификатор.
Кнопка play — картинка в ссылке с aria-label, email — ссылка mailto, открывает почту.

---

## Слайд 5 — Sass: переменные, миксины, вложенность (1 мин)

«Now the styling, done with the Sass preprocessor.

First, variables — I store repeated colours and fonts in variables like `$color-brown`.
If I need to change a colour, I change it in one place.

Second, mixins. `container` is a mixin with a default parameter that sets the width and centers a block;
`center-column` is a mixin for a flex column pattern I repeat in several places. I include them with `@include`.

Third, nested selectors that mirror the BEM structure — child elements are written inside the parent,
and the `&` symbol refers to the parent, for example `&:hover`.»

🔸 Переменные — повторяющиеся цвета и шрифты в одном месте. Миксины container и center-column —
переиспользую через @include. Вложенность с & повторяет структуру BEM.

---

## Слайд 6 — Раскладка: Flexbox, Grid, hover (1 мин)

«For layout I used both Flexbox and CSS Grid.

Flexbox is for one-dimensional layouts — the hero and the menu.
Grid is for two-dimensional ones — the two text columns in the intro and the three blocks in the footer.

The menu has a hover effect: the link reacts on hover, and the active link gets an underline bar
created with an `::after` pseudo-element. The desktop design targets screens 1200 pixels and wider.»

🔸 Flexbox — для меню и hero (одна линия). Grid — для двух колонок текста и футера (сетка).
Hover на меню: ссылка реагирует, у активной полоска через ::after. Десктоп от 1200px.

---

## Слайд 7 — Мобильная версия и бургер (1 мин)

«For mobile I have a separate layout in the markup, and all the responsive rules live in a separate
`mobile.scss` file. The media query decides which layout is shown — it hides the desktop one
and shows the mobile one.

The burger menu is controlled by a small vanilla-JavaScript script.
On click it toggles the `mobile-menu--active` class and updates the `aria-expanded` attribute.
The menu fades in as an overlay, and when the user taps a link, it closes again.»

🔸 Отдельный mobile.scss с медиа-запросами. Запрос решает, какую версию показать. Бургер на JS:
по клику переключает класс mobile-menu--active и aria-expanded. Меню — overlay, клик по ссылке закрывает.

---

## Слайд 8 — Анимация и инструменты (1 мин)

«There are two kinds of animation.
First, hover transforms with transitions — the READ MORE button rotates on hover,
and the play button scales up.
Second, an infinite animation on the logo, written with `@keyframes` —
it zooms and rotates, looping forever. I used `transform` because it's GPU-friendly and runs smoothly.

Finally, the build tools. The Sass CLI compiles SCSS into a normal and a minified CSS file.
PostCSS with Autoprefixer adds vendor prefixes and cssnano minifies; Stylelint checks and fixes my SCSS,
and Prettier formats the code. The result is `style.css` and `style.min.css` in the `dist` folder.»

🔸 Две анимации: hover-трансформы (кнопки) и бесконечная анимация логотипа через @keyframes.
Инструменты: Sass компилирует, Autoprefixer — префиксы, cssnano — сжатие, Stylelint — проверка, Prettier — формат.

---

## Слайд 9 — Заключение (45 сек)

«To recap: I built a responsive page with semantic HTML and BEM,
styled it in Sass with variables, mixins and nesting, using Flexbox and Grid.
I made a mobile version with a working burger menu, added hover and infinite animations,
and cleaned everything up with PostCSS, Stylelint and Prettier.

Thank you for your attention — I'm happy to answer your questions.»

🔸 Итог: адаптивная страница на семантическом HTML и BEM, стили на Sass (переменные, миксины,
вложенность), Flexbox и Grid, мобилка с бургером, анимации, очистка кода. Спасибо за внимание!
