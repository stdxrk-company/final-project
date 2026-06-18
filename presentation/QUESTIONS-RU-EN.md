# Возможные вопросы по коду / Possible questions about the code
### (RU + EN, с краткими ответами / with short answers)

> Формат: **❓ вопрос (RU) / question (EN)** → ответ (RU) / answer (EN).
> Отвечай коротко и по делу. Где можешь — открой файл и покажи строку.

---

## 1. Структура и Sass / Structure & Sass

**❓ Почему ты разделил файлы по папкам? / Why did you split files into folders?**
RU: Для порядка. `src` — исходники, `dist` — готовый результат, `assets` — картинки, `styles` — стили. Так проект понятен и легко поддерживается.
EN: For order. `src` is source code, `dist` is the built result, `assets` holds images, `styles` holds the SCSS. It keeps the project clean and easy to maintain.

**❓ Что такое папка dist? / What is the dist folder?**
RU: «Distribution» — готовый CSS, который видит браузер. Создаётся автоматически при компиляции, руками я её не пишу.
EN: "Distribution" — the compiled CSS the browser actually loads. It's generated automatically on compile, I don't write it by hand.

**❓ Чем отличается style.css от style.min.css? / Difference between style.css and style.min.css?**
RU: Один и тот же CSS. `style.css` — читаемый, с отступами. `style.min.css` — сжатый, без пробелов, весит меньше и грузится быстрее. Сжатый идёт в продакшен.
EN: Same CSS. `style.css` is readable with spacing; `style.min.css` is minified, smaller and loads faster. The minified one is for production.

**❓ Чем отличается CSS от SCSS? / Difference between CSS and SCSS?**
RU: SCSS — это «прокачанный CSS»: переменные, миксины, вложенность. Браузер его не понимает напрямую, поэтому SCSS компилируется в обычный CSS.
EN: SCSS is "CSS with superpowers" — variables, mixins, nesting. The browser can't read it directly, so SCSS is compiled into plain CSS.

**❓ Зачем вообще нужен Sass, если есть CSS? / Why use Sass if CSS exists?**
RU: Меньше повторов. Переменные и миксины пишу один раз и переиспользую. Код чище и его легче менять.
EN: Less repetition. Variables and mixins are written once and reused. The code is cleaner and easier to change.

**❓ В чём разница между переменной и миксином? / Variable vs mixin?**
RU: Переменная хранит одно значение (цвет, шрифт). Миксин — целый набор правил, можно с параметрами.
EN: A variable stores one value (colour, font). A mixin is a whole set of rules, optionally with parameters.

**❓ Как ты подключил mobile.scss к style.scss? / How did you connect mobile.scss?**
RU: Через `@use "sass:meta"` и `@include meta.load-css("mobile")` в конце style.scss — оба файла собираются в один CSS.
EN: With `@use "sass:meta"` and `@include meta.load-css("mobile")` at the end of style.scss — both files compile into one CSS.

---

## 2. HTML и BEM / HTML & BEM

**❓ Что такое семантический HTML? / What is semantic HTML?**
RU: Теги со смыслом (`header`, `nav`, `main`, `footer`) вместо безликих `div`. Помогает доступности и SEO.
EN: Tags with meaning (`header`, `nav`, `main`, `footer`) instead of plain `div`s. Helps accessibility and SEO.

**❓ Что такое BEM? / What is BEM?**
RU: Block-Element-Modifier. Блок (`nav`), элемент через `__` (`nav__link`), модификатор через `--` (`nav__link--active`). Предсказуемые имена классов без конфликтов.
EN: Block-Element-Modifier. Block (`nav`), element with `__` (`nav__link`), modifier with `--` (`nav__link--active`). Predictable class names with no conflicts.

**❓ Покажи пример элемента и модификатора. / Show an element and a modifier.**
RU: `nav__link` — элемент (ссылка в меню), `nav__link--active` — модификатор (активная ссылка).
EN: `nav__link` is the element (a menu link), `nav__link--active` is the modifier (the active link).

**❓ Как открывается почта по клику? / How does the email open on click?**
RU: Ссылка `<a href="mailto:hello@website.com">` — браузер открывает почтовый клиент по умолчанию.
EN: An `<a href="mailto:hello@website.com">` link — the browser opens the default mail client.

**❓ Как сделана кнопка с символом ▶? / How is the ▶ button made?**
RU: HTML-сущностью `&#9654;` — это код символа «треугольник вправо».
EN: With the HTML entity `&#9654;` — the code for the right-pointing triangle.

**❓ Зачем теги aria-label? / Why the aria-label attributes?**
RU: Для доступности — программы для незрячих читают, что это за блок (например «Primary navigation»).
EN: For accessibility — screen readers announce what a region is (e.g. "Primary navigation").

---

## 3. Раскладка / Layout (Flexbox & Grid)

**❓ Где Flexbox, а где Grid? / Where Flexbox, where Grid?**
RU: Flexbox — одномерные раскладки (меню в ряд, hero в столбик). Grid — двумерные (две колонки текста, три блока в футере).
EN: Flexbox for one-dimensional layouts (menu in a row, hero in a column). Grid for two-dimensional ones (two text columns, three footer blocks).

**❓ Что делает grid-template-columns: repeat(2, 1fr)? / What does it do?**
RU: Создаёт две колонки одинаковой ширины. `1fr` — равная доля свободного места.
EN: Creates two equal-width columns. `1fr` means an equal fraction of the free space.

**❓ Как сделан hover на меню? / How is the menu hover made?**
RU: `.nav__link:hover { opacity: .8 }` — ссылка тускнеет. У активной снизу полоска через `::after`.
EN: `.nav__link:hover { opacity: .8 }` dims the link. The active one has a bar underneath via `::after`.

**❓ Как растянул фон на всю ширину? / How is the full-width background done?**
RU: `width: 100vw` + `margin-left: calc(50% - 50vw)` — секция выходит за контейнер на всю ширину экрана, текст внутри остаётся по центру.
EN: `width: 100vw` + `margin-left: calc(50% - 50vw)` makes the section span the full viewport while the inner text stays centered.

---

## 4. Адаптив и бургер / Responsive & burger

**❓ Что такое responsive / адаптивность? / What is responsive design?**
RU: Страница подстраивается под размер экрана: на десктопе один вид, на телефоне другой. Контент один, форма меняется.
EN: The page adapts to the screen size: one layout on desktop, another on mobile. Same content, different shape.

**❓ Что такое media query? / What is a media query?**
RU: Правило «если экран такой-то ширины — применить эти стили». У меня `@media (width <= 600px)` включает мобильную версию.
EN: A rule "if the screen is this wide, apply these styles". Mine, `@media (width <= 600px)`, switches on the mobile version.

**❓ Как переключаются десктоп и мобилка? / How do desktop and mobile switch?**
RU: В HTML две версии. В media query одну прячу (`display: none`), другую показываю (`display: block`).
EN: There are two versions in the HTML. In the media query I hide one (`display: none`) and show the other (`display: block`).

**❓ Как работает бургер-меню? / How does the burger menu work?**
RU: По клику JS переключает класс `mobile-menu--active`. С классом меню видно, без — спрятано. Клик по ссылке закрывает меню.
EN: On click, JS toggles the `mobile-menu--active` class. With the class the menu is visible, without it it's hidden. Clicking a link closes it.

**❓ Почему JavaScript, а не чистый CSS? / Why JavaScript, not pure CSS?**
RU: Нужно запоминать состояние «открыто/закрыто» и менять `aria-expanded`. Это удобнее на JS. (Можно и чек-боксом на CSS, но JS чище.)
EN: We need to track the open/closed state and update `aria-expanded`, which is cleaner in JS. (A CSS checkbox hack works too, but JS is tidier.)

**❓ Что такое aria-expanded? / What is aria-expanded?**
RU: Атрибут доступности — говорит, открыто меню (`true`) или закрыто (`false`).
EN: An accessibility attribute that says whether the menu is open (`true`) or closed (`false`).

---

## 5. Анимации / Animations

**❓ Чем отличается transition от animation? / Transition vs animation?**
RU: Transition — плавный переход между двумя состояниями (например при hover). Animation + `@keyframes` — последовательность кадров, может крутиться бесконечно сама.
EN: Transition is a smooth change between two states (e.g. on hover). Animation with `@keyframes` is a sequence of frames that can loop on its own forever.

**❓ Что такое @keyframes? / What is @keyframes?**
RU: «Раскадровка» анимации: что в начале (`from`/`0%`) и что в конце (`to`/`100%`).
EN: The "storyboard" of an animation: the start (`from`/`0%`) and the end (`to`/`100%`).

**❓ Что делает infinite? / What does infinite do?**
RU: Повторять анимацию бесконечно. У меня логотип крутится и масштабируется без остановки.
EN: Repeat the animation forever. My logo rotates and zooms non-stop.

**❓ Почему transform, а не left/top/width? / Why transform, not left/top/width?**
RU: `transform` и `opacity` считаются на видеокарте (GPU), не вызывают пересчёт раскладки — анимация плавнее.
EN: `transform` and `opacity` are handled by the GPU and don't trigger layout recalculation — the animation is smoother.

**❓ Какие именно эффекты у тебя? / Which effects exactly?**
RU: Кнопка READ MORE поворачивается на hover, кнопка play увеличивается, логотип бесконечно крутится/масштабируется.
EN: The READ MORE button rotates on hover, the play button scales up, and the logo rotates/zooms infinitely.

---

## 6. Инструменты и сборка / Tools & build

**❓ Что такое компиляция Sass? / What is Sass compilation?**
RU: Превращение `.scss` в `.css`, который понимает браузер. Командой `npm run compile`.
EN: Turning `.scss` into `.css` that the browser understands, via `npm run compile`.

**❓ Что делает Autoprefixer? / What does Autoprefixer do?**
RU: Добавляет вендорные префиксы (`-webkit-`, `-moz-`) для поддержки старых браузеров.
EN: Adds vendor prefixes (`-webkit-`, `-moz-`) for older-browser support.

**❓ Что делает cssnano? / What does cssnano do?**
RU: Минифицирует CSS — убирает пробелы и переносы, файл становится меньше.
EN: Minifies CSS — removes spaces and line breaks so the file gets smaller.

**❓ Что делает Stylelint? / What does Stylelint do?**
RU: Проверяет SCSS на ошибки и стилевые проблемы, многое чинит автоматически.
EN: Checks SCSS for errors and style issues and auto-fixes many of them.

**❓ Что делает Prettier? / What does Prettier do?**
RU: Автоматически форматирует код — ровные отступы и единый стиль.
EN: Automatically formats the code — consistent indentation and one style.

**❓ Зачем .gitignore и node_modules? / Why .gitignore and node_modules?**
RU: `node_modules` — сотни МБ зависимостей, ставятся командой `npm install`. В репозиторий их не кладут, поэтому исключаю через `.gitignore`.
EN: `node_modules` is hundreds of MB of dependencies installed via `npm install`. They don't belong in the repo, so I exclude them with `.gitignore`.

**❓ Что такое npm scripts? / What are npm scripts?**
RU: Команды в `package.json` (`compile`, `lint`, `format`), которые запускают инструменты одной строкой.
EN: Commands in `package.json` (`compile`, `lint`, `format`) that run the tools with a single line.

---

## ⚠️ Каверзные вопросы — будь честен / Tricky questions — be honest

**❓ Покажи, как prod удаляет неиспользуемый CSS. / Show how prod removes unused CSS.**
RU (честно): Сейчас `prod` делает только компиляцию и минификацию через Sass. PostCSS-конфиг с autoprefixer и cssnano настроен, но PurgeCSS ещё не подключён — это следующий шаг.
EN (honest): Right now `prod` only compiles and minifies via Sass. The PostCSS config with autoprefixer and cssnano is set up, but PurgeCSS isn't wired in yet — that's the next step.

**❓ Почему брейкпоинт 600px, а не 768px? / Why a 600px breakpoint, not 768px?**
RU (честно): Я выбрал 600px как точку переключения на мобильную версию; по критериям ожидается 768px — это легко поправить одной строкой в mobile.scss.
EN (honest): I used 600px as the switch to mobile; the rubric expects 768px — it's a one-line change in mobile.scss.

**❓ Иконка бургера меняется на крестик? / Does the burger icon change to an X?**
RU (честно): Сейчас при открытии меняется класс и лёгкий масштаб, но иконка остаётся «полосками». Смену на крестик можно добавить переключением классов `fa-bars` ↔ `fa-xmark`.
EN (honest): Right now opening it changes a class and a slight scale, but the icon stays as bars. Switching to an X can be added by toggling `fa-bars` ↔ `fa-xmark`.

---

💡 Совет: если не знаешь ответ — не выдумывай. Скажи честно: «This part I'd improve / I'm not fully sure, but my approach was…». Честность ценится выше, чем выдумка.
💡 Tip: if you don't know — don't invent. Say honestly: "This part I'd improve / I'm not fully sure, but my approach was…". Honesty scores better than guessing.
