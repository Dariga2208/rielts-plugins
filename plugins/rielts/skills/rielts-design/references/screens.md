# Rielts — ключевые экраны и рецепты сборки

Файл **Rielts**, fileKey `eqGHSfkpjFV5dH2n0bqiGF`.
Десктоп: страница **rielts** (1440 × 1024). Мобилка: страница **Key screens — Mobile** (375, собрана из системы — образец).

## Каркас экрана

Все экраны одной платформы — **одного размера**: Mobile 375 × 812, Desktop 1440 × 1024. Длинный контент не растягивает фрейм, а прокручивается.

```
root (auto layout vertical, gap 0, fill surface/page, мода Platform,
      размер FIXED 375×812 / 1440×1024, clipsContent = true, overflowDirection = 'VERTICAL')
├─ decor            эллипсы decor/*, Absolute, в углах (260 сверху-справа; 200 снизу-слева, y = 812 − 120)
├─ header           Header (Guest/Member) | Onboarding header | своя панель теста
├─ content          vertical, padding-x layout/margin, top space/24, bottom space/32, gap space/24, Hug
├─ tab-bar-offset   только при Tab bar: пустой фрейм, Fill по ширине, height ← layout/tab-bar (72)
└─ tab-bar          только Mobile + Member: ПОСЛЕДНИЙ ребёнок, Absolute, x 0, y = 812 − высота,
                    constraints {horizontal:'STRETCH', vertical:'MAX'}, root.numberOfFixedChildren = 1
```

Tab bar всегда прибит к нижнему краю экрана (fixed при скролле в прототипе), а не стоит в конце контента. `tab-bar-offset` нужен, чтобы последний блок прокручивался выше Tab bar, а не прятался под ним.

```js
const tab = /* инстанс Tab bar */; root.appendChild(tab);
tab.layoutPositioning = 'ABSOLUTE'; tab.x = 0; tab.y = 812 - tab.height; tab.resize(375, tab.height);
tab.constraints = { horizontal: 'STRETCH', vertical: 'MAX' };
root.numberOfFixedChildren = 1;            // последний ребёнок = закреплён при скролле
root.primaryAxisSizingMode = 'FIXED'; root.resize(375, 812); root.overflowDirection = 'VERTICAL';
```

Блок-карточка внутри content (не компонент — контейнер): auto layout vertical, padding space/20, gap space/12 (или space/4 для списков), radius/xl, fill surface/card, stroke border/default · stroke/strong. Тоны: surface/selected (акцент), surface/highlight (совет/рекомендация), status/error-bg (алерт, без рамки), surface/subtle (шапка профиля).

## Карта экранов

| Экран | Desktop node | Mobile node | Шапка | Состав |
|---|---|---|---|---|
| Main page | `1:2` | `115:4` | Header Guest | Heading Center · Button Primary L · Secondary L · Body/S |
| Log in | `2:46` | `115:39` | Header Guest | Heading · Input L ×2 (пароль: Eye Off) · чекбокс* + Button Ghost M · Primary L · Secondary L · ссылка |
| email error | `3:155` | `115:99` | Header Guest | Input Error + Helper · алерт status/error-bg |
| passord error | `3:116` | `115:146` | Header Guest | алерт · Input Error · Ghost «Reset your password» |
| Create | `3:350` | `115:193` | Header Guest | Input L ×3 (ошибки) · чекбокс* · Primary L |
| Email code | `13:880` | `115:244` | Header Guest | Heading · OTP digit ×6 · Body/S text/error · Primary L |
| reset password | `3:194` | `116:143` | Header Guest | Ghost M + Arrow Left · Heading · Input · Primary L |
| email app | `3:233` | `116:183` | Header Guest | Heading · Primary L · Body/S |
| New password | `3:272` | `116:204` | Header Guest | Input + правила (Status icon S + Body/S) |
| Password update | `3:311` | `116:264` | Header Guest | Status icon L · Heading · Primary L |
| Onboarding 1–4 | `39:38` `46:99` `47:135` `47:157` | `117:220` `117:277` `117:319` `117:370` | Onboarding header (Value 20/40/60/80) | Heading · Choice card (стек или 2×2) · Primary L |
| Onboarding 5 | `47:179` | `117:419` | Onboarding header, Right Label «Step 5 of 5», Value 100 | Status icon L · Heading · карточка с List item Switch · Primary L |
| Free trial | `50:265` | `118:369` | Onboarding header 40 | преимущества: Status icon S + Label/M + Body/S · Primary L · Ghost M |
| Prices | `50:328` | `118:423` | Onboarding header 80 | Choice card ×2 + Badge Strong · Primary L · Ghost M |
| Explanation | `50:359` | `118:473` | Onboarding header 100, «Step 3 of 3» | таймлайн* · Primary L · Caption |
| Home | `53:435` | `119:427` | Header Member · Tab Home | Heading Left · карточка surface/selected + Button Primary M · Stat card ×3 · карточка List item Chevron |
| Practice | `58:848` | `119:564` | Header Member · Tab Practice | Heading · Choice card ×3 · Primary L + Arrow Right |
| Ielts reading | `58:917` | `119:659` | своя панель: Ghost «Exit» + Time / Clock + H2 text/accent | Chip-инструменты · пассаж · вопросы с Chip · Question number · Primary L |
| Results reading | `58:1082` | `120:659` | Header Member · Tab Practice | Stat card · List item Badge · совет surface/highlight · Status icon S · Primary + Secondary |
| Your skills | `53:565` | `120:809` | Header Member · Tab Progress | карточки навыков* surface/skill-* · график* · рекомендация + Primary M |
| Recent results | `53:704` | `120:914` | Header Member · Tab Progress | List item Chevron · карточка + H2 text/accent + Primary L |
| Profile | `59:1199` | `121:876` | Header Member · Tab Profile | Avatar L · Badge · Stat card · Progress Strong M · Badge Accent/Neutral · List item |
| Settings | `61:1443` | `121:1051` | Header Member · Tab Profile | Input M (селекты) · List item Switch · List item Badge · Log out (List item, title text/error) · Primary L |

## Разделы Tab bar на мобилке (Key screens — Mobile)

Каждый раздел Tab bar — свой ряд, минимум 6 экранов, слева направо по пути пользователя, стрелки с действием между соседями. Первый экран ряда — вход из Tab bar. Экраны только с mobile node — мобильные, десктопной пары пока нет.

| Ряд (y) | Экраны → mobile node |
|---|---|
| A · Home (2000) | Home `119:427` → Today’s plan `163:1330` → Writing task `163:1492` → Essay sent `164:1439` → Streak `164:1599` → Daily reminder `164:1774` |
| B · Practice (3000) | Practice `165:1657` → Reading practice `119:564` → Ielts reading `119:659` → Ready to submit `165:1821` (без Tab bar, режим теста) → Results reading `120:659` → Retry mistakes `165:1963` |
| C · My plan (4000) | My plan `166:1825` → Change plan `166:2075` → Plan updated `166:2259` → Exam timeline `167:2104` → Book mock exam `167:2306` → Mock booked `167:2450` |
| D · Progress (5000) | Your skills `120:809` → Reading skill `168:2323` → Recent results `120:914` → Result details `168:2523` → Band goal `168:2715` → Weekly report `168:2907` |
| E · Profile (6000) | Profile `121:876` → Settings `121:1051` → Rielts Plus `169:2655` → Billing plan `169:2814` → Plan changed `169:2922`; ветка (7000): Profile → Edit profile `169:3042` |

Колонки x: −1081 · −416 · 239 · 909 · 1557 · 2214. Заметка (Note) под экраном (y + 836); у первой колонки — слева (x − 352).

Сквозные данные (не менять по одному экрану): Dari Z., сегодня Fri, 23 Oct; экзамен Wed, 16 Dec — 54 days; band 6.5, цель 7.0 (Listening 7.0 · Reading 6.5 · Writing 6.0 · Speaking 6.0); серия 12 days, лучшая 21; цель дня 30 min, сделано 20; неделя 4 h 10 min всего, 2 h 20 min по плану; Rielts Plus trial — 4 days left, оплата 27 Oct; Yearly 7990 ₸ / month (95880 ₸ в год), Monthly 9990 ₸.

Рецепты новых экранов: итог действия (Essay sent, Plan updated, Mock booked, Plan changed) — Status icon L по центру · Heading Center · карточка List item · Primary L (+ Secondary / Ghost). Выбор времени / даты / тарифа — Choice card стеком, у одного Selected + Meta. Дни недели — Chip в ряд с переносом (Selected = день учёбы / выполнен). Разбор по критериям и типам вопросов — List item Trailing=Badge с оценкой.

\* локальные элементы (не в системе, см. «Чего нет в системе» в SKILL.md) — собираются фреймами на токенах.

## Desktop ↔ Mobile

| Desktop | Mobile |
|---|---|
| Header Platform=Desktop, навигация в шапке | Header Platform=Mobile + Tab bar внизу |
| Stat card в ряд 3–4 | ряд из 2 + одна на всю ширину |
| Карточки рядом (Skills + Badges) | стопкой |
| Сетка навыков 4 в ряд | 2 × 2 |
| Тест: пассаж и вопросы в две колонки | пассаж, затем вопросы; номера вопросов в ряд с обрезкой |
| Кнопки «Next: … →» внизу экрана | не нужны — навигация через Tab bar |
| Hover-состояния | нет; только Default / Pressed |
