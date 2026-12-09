# Rielts — ключи компонентов

Файл: **Rielts**, fileKey `eqGHSfkpjFV5dH2n0bqiGF`. Библиотека опубликована.

Как вставлять:

```js
// набор вариантов → нужный вариант → инстанс
const set = await figma.importComponentSetByKeyAsync('46d4718ef1f686237b200ba82e96ccef12f3c64d'); // Button
const comp = set.children.find(c => c.name === 'Variant=Primary, Size=L, State=Default');
const btn = comp.createInstance();
// свойства: имя до '#' совпадает с колонкой «Свойства»
const cp = btn.componentProperties;
const key = name => Object.keys(cp).find(k => k.split('#')[0] === name);
btn.setProperties({ [key('Label')]: 'Log in' });
// одиночный компонент (не набор) — importComponentByKeyAsync(key)
```

**Внутри самого файла Rielts — только `figma.getNodeByIdAsync(nodeId)`**, не импорт по ключу: импорт создаст в исходнике удалённые копии системы. Ключи — для других файлов.

Если свойства нет («Could not find a component property») или компонент выглядит иначе, чем здесь описано, — библиотеку не переопубликовали после изменений. Попроси опубликовать, не обходи.

Имя варианта всегда в порядке свойств из колонки «Варианты», через `, `.
Instance swap принимает id/ключ иконки из [icons.md](icons.md).

---

## Button

Страница **Button** · node `107:146` · key `46d4718ef1f686237b200ba82e96ccef12f3c64d` · COMPONENT_SET

| Варианты | Значения |
|---|---|
| Variant | Primary · Secondary · Ghost |
| Size | M · L |
| State | Default · Hover · Pressed · Disabled |

| Свойство | Тип | По умолчанию |
|---|---|---|
| Label | TEXT | Continue |
| Show Icon Left | BOOLEAN | false |
| Icon Left | INSTANCE_SWAP | Arrows / Arrow Left |
| Show Icon Right | BOOLEAN | false |
| Icon Right | INSTANCE_SWAP | Arrows / Arrow Right |

Описание: Primary — одно главное действие на экран. Secondary — альтернатива рядом с Primary или возврат. Ghost — текстовое действие (Forgot password?, Maybe later, Skip). Size L — главные формы и онбординг (64 desktop / 52 mobile), Size M — действия в карточках (40 / 44). Hover только на десктопе.

Слои: `icon-left`, `label`, `icon-right`.

## Input

Страница **Input** · node `108:114` · key `b1d5dad4eaa6c47345970d07491b3cf864beba4e` · COMPONENT_SET

| Варианты | Значения |
|---|---|
| Size | M · L |
| State | Default · Focus · Error · Disabled |
| Content | Placeholder · Value |

| Свойство | Тип | По умолчанию |
|---|---|---|
| Label | TEXT | Email |
| Show Label | BOOLEAN | true |
| Value | TEXT | dari@example.com |
| Helper | TEXT | Use at least 8 characters |
| Show Helper | BOOLEAN | false |
| Show Icon Right | BOOLEAN | false |
| Icon Right | INSTANCE_SWAP | Actions / Eye Off |

Описание: поле с лейблом и подсказкой. L — авторизация, M — настройки и селекты. Ошибка: State=Error + Show Helper=true + текст в Helper. Пароль: Icon Right = Actions / Eye Off. Селект: Icon Right = Arrows / Chevron Down (дата — Navigation / Calendar).

Слои: `label`, `field` → `value`, `icon-right`; `helper`.

## Choice card

Страница **Choice card** · node `109:30` · key `d2921566d0d6889d94defc3dc718f05792af1d95` · COMPONENT_SET

| Варианты | Значения |
|---|---|
| State | Default · Hover · Selected · Disabled |

| Свойство | Тип | По умолчанию |
|---|---|---|
| Title | TEXT | Full test |
| Description | TEXT | 3 passages · 40 questions · 60 min |
| Show Description | BOOLEAN | true |
| Meta | TEXT | Like the real exam |
| Show Meta | BOOLEAN | false |

Описание: выбор варианта из 2–4 (тип практики, целевой band, тип экзамена, тариф). Галочка появляется только в State=Selected. Стек или сетка 2×2, gap space/12, ширина Fill.

Слои: `text` → `title`, `description`; `meta`; `check`.

## Chip

Страница **Chip** · node `109:67` · key `7cffa4090f575bb9e922778d81eeb839dc22f472` · COMPONENT_SET

| Варианты | Значения |
|---|---|
| State | Default · Hover · Selected · Highlight |

| Свойство | Тип | По умолчанию |
|---|---|---|
| Label | TEXT | True |
| Show Icon | BOOLEAN | false |
| Icon | INSTANCE_SWAP | Actions / Flag |

Описание: ответы True / False / Not Given и инструменты теста (Highlight, Notes, Aa, Flag). Высота size/control-s. Ряд — gap space/8.

## Question number

Страница **Question number** · node `109:96` · key `4228e3b35da7ac9465f9bb09003f65d6c3860644` · COMPONENT_SET

| Варианты | Значения |
|---|---|
| State | Default · Answered · Current · Flagged |

| Свойство | Тип | По умолчанию |
|---|---|---|
| Number | TEXT | 8 |

Описание: нижняя панель теста. Current — ровно один. На мобилке ряд обрезается и скроллится по горизонтали.

## Badge

Страница **Badge** · node `109:156` · key `69644be95a561e3d2f8e4d7762ca4628594c7486` · COMPONENT_SET

| Варианты | Значения |
|---|---|
| Tone | Neutral · Accent · Strong · Success · Warning · Info · Streak |

| Свойство | Тип | По умолчанию |
|---|---|---|
| Label | TEXT | 12 day streak |
| Show Icon | BOOLEAN | false |
| Icon | INSTANCE_SWAP | Status / Flame |

Описание: неинтерактивная метка. Streak (+ Show Icon, Status / Flame) — серия дней. Success — цель. Warning — дата экзамена. Neutral — тариф / ещё не полученная награда. Strong — Best value. Accent — Today’s plan, полученная награда. Info — Change в Settings.

## Avatar

Страница **Avatar** · node `109:184` · key `a31640c20d922a059323b21bad23a7d8e5cbedda` · COMPONENT_SET

| Варианты | Значения |
|---|---|
| Size | S (32) · L (96) |

| Свойство | Тип | По умолчанию |
|---|---|---|
| Initials | TEXT | DZ |

## Progress bar

Страница **Progress bar** · node `109:205` · key `b5e2e3c8c23d198cf8728bf8cb73773fb84dfc4b` · COMPONENT_SET

| Варианты | Значения |
|---|---|
| Tone | Accent · Strong |
| Size | S (8) · M (12) |
| Value | 0 · 20 · 40 · 60 · 80 · 100 |

Свойств нет. Процент — только вариантом Value (ближайший). Ширина инстанса Fill. Accent S — шаги онбординга; Strong M — цель дня и навыки.

## Switch

Страница **Switch** · node `109:227` · key `023af6f6b1ef0a7e6c8359bdad3a65c9dec0a3e0` · COMPONENT_SET

| Варианты | Значения |
|---|---|
| Value | Off · On |

Обычно внутри List item (Trailing=Switch); переключать вложенный инстанс `trailing` через `setProperties({Value:'Off'})`.

## OTP digit

Страница **OTP digit** · node `109:251` · key `bfab934b085dfdcd86b1ff5dc8e5b5651d66805d` · COMPONENT_SET

| Варианты | Значения |
|---|---|
| State | Empty · Active · Filled · Error |

| Свойство | Тип | По умолчанию |
|---|---|---|
| Digit | TEXT | 4 (только Filled и Error) |

6 ячеек в ряд, gap space/8 (mobile) / space/16 (desktop), ряд по центру.

## Status icon

Страница **Status icon** · node `109:284` · key `e8ee9cbcc28b5f654583be85b20985b1f123a0c9` · COMPONENT_SET

| Варианты | Значения |
|---|---|
| Type | Success · Error |
| Size | S (24) · L (96) |

S — маркер пункта списка и результата ответа; L — крупный итог экрана (Password updated, Your plan is ready).

## Stat card

Страница **Stat card** · node `109:299` · key `ddcde960d4d614742c971ca851506682b86766f7` · COMPONENT (одиночный → `importComponentByKeyAsync`)

| Свойство | Тип | По умолчанию |
|---|---|---|
| Label | TEXT | Estimated band |
| Value | TEXT | 6.5 |
| Caption | TEXT | Goal 7.0 · exam in 54 days |
| Show Caption | BOOLEAN | true |
| Show Progress | BOOLEAN | false |

Вложенный `progress` = Progress bar Strong M (Value по умолчанию 60).

## List item

Страница **List item** · node `110:41` · key `f17809a7e2e2aa5944e0b18d8e35529d29373dbe` · COMPONENT_SET

| Варианты | Значения |
|---|---|
| Trailing | None · Chevron · Switch · Badge |

| Свойство | Тип | По умолчанию |
|---|---|---|
| Title | TEXT | Daily practice |
| Subtitle | TEXT | Every day at 19:00 |
| Show Subtitle | BOOLEAN | true |
| Show Icon | BOOLEAN | false |
| Icon | INSTANCE_SWAP | Actions / Log Out |
| Show Divider | BOOLEAN | true |

У последней строки группы Show Divider=false. Правый элемент — вложенный инстанс `trailing` (Switch или Badge Info: меняйте Value / Label). Log out: fill слоя `title` → text/error.

## Heading

Страница **Heading** · node `110:65` · key `1abb722892f7f23c4453ef27c01769aee713bda4` · COMPONENT_SET

| Варианты | Значения |
|---|---|
| Align | Center · Left |

| Свойство | Тип | По умолчанию |
|---|---|---|
| Title | TEXT | Welcome back |
| Subtitle | TEXT | Log in to your Rielts account. |
| Show Subtitle | BOOLEAN | true |

Center — авторизация, онбординг, тарифы, Reading practice. Left — экраны после входа.

## Header

Страница **Header** · node `111:73` · key `2793f3f9df56d7db0f2b7138665c4a0710deee7c` · COMPONENT_SET

| Варианты | Значения |
|---|---|
| Platform | Desktop (1440 × 80) · Mobile (375 × 56) |
| User | Guest · Member |

Свойств нет. Вложенные: `logo` (Header / Logo), `nav` → `nav-item` (Header / Nav item), `actions` → `sign-up` / `menu` / `streak` + `avatar`. Активный раздел на десктопе — `nav-item` State=Active.

### Header / Logo

node `111:2` · key `4ff0e0c357ebd3ade4a07c76f456534d8a91da5e` · COMPONENT. Только внутри Header, обложек.

### Header / Nav item

node `111:9` · key `2b56f51347dcc6a62a20fc78549f625f3657e6f0` · COMPONENT_SET · State: Default · Active · свойство Label (TEXT, Home).

## Tab bar

Страница **Tab bar** · node `112:168` · key `e28516989d051da961aaa1c60debc8cfe6051236` · COMPONENT_SET

| Варианты | Значения |
|---|---|
| Active | Home · Practice · My plan · Progress · Profile |

Только Mobile, последним ребёнком корневого фрейма, ширина Fill.

### Tab bar / Item

node `112:12` · key `856fa668f86864eaf0e80172c9f1987d6345a919` · COMPONENT_SET · State: Default · Active · свойства Label (TEXT), Icon (INSTANCE_SWAP).

## Onboarding header

Страница **Onboarding header** · node `112:187` · key `b54fbb246f0d9995e8f5d2260dbbd5dc45544823` · COMPONENT

| Свойство | Тип | По умолчанию |
|---|---|---|
| Show Back | BOOLEAN | true |
| Right Label | TEXT | Skip |

Вложенный `progress` (Progress bar Accent S, exposed): шаг через `setProperties({Value:'40'})` на вложенном инстансе.

## Note

Страница **Note** · node `132:6` · key `78f7ad9f8628226ad61c05b63b61706652a34645` · COMPONENT

| Свойство | Тип | По умолчанию |
|---|---|---|
| Title | TEXT | Правило |
| Show Title | BOOLEAN | true |
| Text | TEXT | Что на экране важно и почему: правило, лимит, поведение. |

Ширина 320 (FIXED), высота по тексту. Fill surface/highlight, radius/lg, padding space/16, gap space/4. Слои: `title` (Caption, text/secondary), `text` (Body/S, text/primary).

Только для секций сценариев: заметка к экрану рядом с ним, не внутри экрана. Открытые вопросы сюда не пишут — они остаются в брифе.
