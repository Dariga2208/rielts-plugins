---
name: rielts-design
description: "v1.0.2 — Сборка макетов в Figma на дизайн-системе Rielts (приложение подготовки к IELTS): каталог компонентов с ключами, токены Theme/Scale/Platform, текстовые стили, иконки, размеры Mobile/Desktop, правила консистентности. Use when building or editing any Rielts screen, form, onboarding step, test/quiz screen, results, profile, settings, modal or mobile/desktop layout in the Rielts Figma file or a file that uses the Rielts library; when choosing a component, color, spacing, radius, text style, icon or size; when adapting a desktop screen to mobile (375) or back; when reviewing a mockup for consistency. Триггеры: Rielts, IELTS, собери экран, сделай мобильную версию, макет, дизайн-система, компонент, токен."
---

# Дизайн-система Rielts — как собирать макеты

Файл-источник: **Rielts**, fileKey `eqGHSfkpjFV5dH2n0bqiGF` (и система, и экраны продукта, и иконки).
Библиотека опубликована: в других файлах компоненты и переменные импортируются по ключам.

Продукт: подготовка к IELTS, пользователи с разным опытом → интерфейс простой и спокойный. Desktop 1440 и Mobile 375. Тема одна — Light. Язык интерфейса — английский. Подробно: [references/product.md](references/product.md).

## Как устроен скилл

| Справочник | Что внутри | Когда открывать |
|---|---|---|
| [references/keys.md](references/keys.md) | ключи и node id компонентов, варианты, свойства, имена слоёв | пишешь скрипт сборки, вставляешь компонент |
| [references/tokens.md](references/tokens.md) | переменные с ключами и значениями по модам, текстовые стили, тень | красишь, ставишь отступы, радиусы, текст |
| [references/icons.md](references/icons.md) | 22 иконки: имена, ключи, где используются | нужна иконка |
| [references/screens.md](references/screens.md) | каркас экрана, карта 26 экранов (desktop ↔ mobile node id), рецепты | собираешь или адаптируешь экран |
| [references/product.md](references/product.md) | техзадание и инвентаризация | спорное решение, нужно понять «зачем» |
| [references/changelog.md](references/changelog.md) | история версий | выпускаешь новую версию |

## Железные правила

1. **Сначала компоненты системы.** Кнопка, поле, карточка выбора, бейдж, строка списка, шапка — только инстансы из keys.md. Иначе макет разъедется с системой при первом обновлении библиотеки.
2. **Не детачить инстансы.** Нужного варианта или свойства нет — скажи об этом и предложи ближайший, не рисуй копию.
3. **Никаких сырых значений.** Цвет — только Theme-переменные (не Primitives, не HEX). Отступы и gap — `space/*`, радиусы — `radius/*`, рамки — `stroke/*`. Текст — только текстовые стили. Причина: тема и платформа переключаются модами, сырые числа не переключатся.
   **Цвет текста — отдельно.** Текстовый стиль не хранит цвет: новый текстовый слой по умолчанию чёрный HEX. Каждому своему тексту сразу ставь fill на `text/primary` / `text/secondary` / `text/accent` и т. д.
4. **Платформа — мода, а не отдельные размеры.** На корневом фрейме экрана ставь моду коллекции Platform: Mobile (`105:3`) или Desktop (`105:4`). Высоты контролов, отступ экрана и размеры H1/H2/H3, Body/L, Label/L меняются сами.
5. **Заголовок экрана — только компонент Heading**, один на экран. Отдельный текстовый слой H1 не используется: Heading держит связку title + subtitle и правильные отступы.
6. **Одна Primary-кнопка на экран.** Альтернатива — Secondary, текстовое действие — Ghost.
7. **В одной строке — один размер контролов.** Поле L рядом с кнопкой M — ошибка.
8. **Иконки только из пака**, outline 1.5, через INSTANCE_SWAP в компонентах. Цвет — fill слоя `icon` на `icon/*`.
9. **Страница sandbox — архив**, не образец. Образцы экранов — страницы rielts (desktop) и Key screens — Mobile.

## Где ты работаешь — от этого зависит, как брать компоненты

| Файл | Компоненты | Переменные и стили | Мода Platform |
|---|---|---|---|
| **Rielts** (fileKey `eqGHSfkpjFV5dH2n0bqiGF`) — сам источник | `figma.getNodeByIdAsync(nodeId)` по node id из keys.md | `getLocalVariablesAsync()` / `getLocalTextStylesAsync()`, поиск по имени | коллекция `VariableCollectionId:105:82`, Mobile `105:3`, Desktop `105:4` |
| **Любой другой файл** продукта | `importComponentSetByKeyAsync(key)` / `importComponentByKeyAsync(key)` | `importVariableByKeyAsync(key)` / `importStyleByKeyAsync(key)` | коллекцию бери у импортированной переменной Platform (`v.variableCollectionId`), моду — по имени `'Mobile'` / `'Desktop'`: id в чужом файле другие |

В файле Rielts **не импортируй по ключу**: Figma создаст удалённые копии системы внутри её же исходника (`remote: true`) — дубли компонентов и переменных.

## Каталог: что когда брать

| Задача | Компонент | По умолчанию |
|---|---|---|
| Главное действие экрана | Button, Variant=Primary | Size=L в формах и онбординге, Fill по ширине колонки |
| Альтернатива / возврат | Button, Variant=Secondary | тот же Size, что у Primary рядом |
| Текстовое действие (Forgot password?, Skip, Maybe later) | Button, Variant=Ghost | Size=M, Hug |
| Действие внутри карточки | Button Primary / Secondary | Size=M |
| Ввод текста, email, пароль | Input | Size=L, Content=Placeholder пока пусто |
| Выпадающий выбор (Target band, Exam date) | Input + Show Icon Right, Icon Right = Arrows / Chevron Down | Size=M |
| Выбор 1 из 2–4 с описанием | Choice card | State=Selected у одного |
| Короткий ответ True/False/Not Given, инструмент теста | Chip | Selected у выбранного |
| Навигация по вопросам теста | Question number | Current у одного |
| Метка, статус, серия дней | Badge | Tone по смыслу (keys.md) |
| Числовой показатель (band, streak, время) | Stat card | Show Progress для цели дня |
| Прогресс шагов / цели / навыка | Progress bar | Accent S — онбординг; Strong M — цели и навыки |
| Строка в списке, настройка, меню | List item | Trailing по правому элементу |
| Вкл/выкл настройки | List item Trailing=Switch | меняй Value у вложенного `trailing` |
| Код из письма | OTP digit × 6 | Filled / Error |
| Итог успеха/ошибки, пункт списка преимуществ | Status icon | L — итог экрана, S — в строке |
| Заголовок экрана | Heading | Align=Center (гость, онбординг), Left (после входа) |
| Шапка | Header | Platform по моде экрана; User=Guest до входа, Member после |
| Шапка онбординга / тарифа | Onboarding header | Value прогресса по шагу, Right Label «Skip» или «Step N of N» |
| Навигация разделов на мобилке | Tab bar | Active = раздел экрана |
| Аватар | Avatar | S в шапке, L в профиле |

## Размеры

| Size | Mobile | Desktop | Переменная | Где |
|---|---|---|---|---|
| S | 36 | 32 | size/control-s | Chip, Question number, Nav item |
| M | 44 | 40 | size/control-m | кнопки в карточках, селекты, поля в Settings |
| L | 52 | 64 | size/control-l | формы авторизации, онбординг, главные CTA |

Отступ экрана `layout/margin` 16 / 64. Колонка форм `layout/content-max` 343 / 560 (на десктопе формы и онбординг — по центру этой ширины). Тач-зона на мобилке ≥ 44 × 44.

Типичные отступы: между блоками экрана space/24; внутри формы между полями space/16; внутри карточки padding space/20, gap space/12; между заголовком и подзаголовком — внутри Heading.

## Сборка экрана

Каркас, порядок слоёв и закрепление Tab bar — в [references/screens.md](references/screens.md). Коротко:

1. Корневой фрейм: auto layout vertical, fill `surface/page`, мода Platform. **Размер фиксированный и одинаковый для всех экранов**: 375 × 812 (Mobile) или 1440 × 1024 (Desktop), clip content, `overflowDirection='VERTICAL'` — длинный контент прокручивается, фрейм не растёт.
2. Шапка: Header / Onboarding header (или своя панель на экране теста).
3. `content`: padding-x `layout/margin`, gap space/24, Heading первым.
4. Блоки: компоненты; группирующая карточка — фрейм на токенах (surface/card + border/default + radius/xl + space/20).
5. Mobile + Member: после content — пустой `tab-bar-offset` (height ← `layout/tab-bar`), затем **Tab bar прибит к низу экрана**: последний ребёнок, Absolute, `y = 812 − высота`, constraints bottom + stretch, `numberOfFixedChildren = 1`. Не ставить Tab bar просто в конец потока — он уедет вниз за длинным контентом.
6. Декор: 1–2 эллипса `decor/*`, Absolute, в углах, не перекрывать контент.

### Адаптация desktop → mobile

Header Desktop → Header Mobile + Tab bar; ряды карточек → стопки или 2 × 2; две колонки теста → одна; кнопки «Next: … →» убрать (навигация в Tab bar); Hover-состояния не использовать. Таблица соответствий — в screens.md.

## Подвохи Plugin API (уже наступали)

- Ширину вложенного слоя в инстансе через API не поменять. Поэтому процент Progress bar — вариант **Value** (0/20/40/60/80/100), не ресайз слоя `fill`.
- После `resize()` фрейм становится FIXED по обеим осям — снова ставь `primaryAxisSizingMode='AUTO'` / `layoutSizingVertical='HUG'`.
- `layoutSizingHorizontal='FILL'` ставь только после `appendChild` в auto layout. Ghost-кнопкам в строке — `HUG`.
- Свойства инстанса ищи по имени до `#`: `Object.keys(inst.componentProperties).find(k => k.split('#')[0] === 'Label')`.
- После INSTANCE_SWAP иконки заново задай fill её слоя `icon`.
- Вложенные инстансы меняются через `setProperties` на самом вложенном узле: активный раздел десктопной шапки — `header.findAll(n => n.name === 'nav-item')` → `setProperties({State: 'Active'|'Default'})` по Label; тон бейджа в List item — `trailing.setProperties({Tone: 'Success'})`; Switch — `trailing.setProperties({Value: 'Off'})`.
- **«Could not find a component property …» или компонент выглядит не так, как в keys.md** (например, у кнопки фиксированная ширина и подпись вылезает) — значит, в файле-источнике есть изменения, а библиотеку не переопубликовали. Не обходи и не детачь: скажи пользователю опубликовать библиотеку (Assets → Libraries → Publish) и обновить её в файле продукта.
- Проверка перед сдачей (раз за экран): пройди по своим слоям вне инстансов и найди SOLID-заливки/обводки без `boundVariables.color`, TEXT без `textStyleId`, padding/gap/радиусы > 0 без привязки. Список должен быть пустым.

## Чего в системе нет

Не собирать недостающий компонент из фреймов «под систему». Скажи, чего не хватает, и предложи ближайший существующий.

Локальные элементы (по одному экрану, живут только в файле продукта, собираются фреймами **на токенах**): чекбокс Remember me / согласие с условиями, столбчатый график недели, таймлайн пробного периода, карточка цены, выпадающее меню профиля, панель таймера теста. Если такой элемент понадобился на втором экране — это кандидат в систему: сообщи, не дублируй.

Нет: тёмной темы, модалок/drawer, таблиц, toast, табов-сегментов, чекбокса/радио как компонентов, фото-аватаров.

## Порядок работы

1. Правила и каталог — отсюда; состав похожего экрана — screens.md.
2. Ключи — keys.md, токены — tokens.md, иконки — icons.md.
3. Сборка инстансами, с модой Platform на корневом фрейме.
4. Скриншот и сверка с правилами перед сдачей: нет сырых HEX и чисел, нет детачей, одна Primary, текст не обрезан, высота экрана растёт под контент.
