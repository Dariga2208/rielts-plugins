# Rielts — иконки

Пак лежит в том же файле, страница **Icons** (fileKey `eqGHSfkpjFV5dH2n0bqiGF`).

## Как устроены

- Стиль один: **outline, толщина 1.5**, скруглённые концы. Другие стили (filled, duotone) не используются.
- Кадр 24 × 24, рабочая область 20 × 20. Каждая иконка — компонент.
- Имя: `Категория / Имя` — `Arrows / Arrow Left`. Ищи по этому имени.
- Внутри один объединённый вектор `icon`; его fill привязан к `icon/primary`. Цвет меняй только fill слоя `icon` на Theme-переменную (`icon/secondary`, `icon/accent`, `text/inverse`, `status/error`…).
- В Button / Input / Chip / Badge / List item / Tab bar / Item иконку ставь через свойство INSTANCE_SWAP, не вставляй отдельным слоем.
- Нужной иконки нет — скажи об этом. Не рисовать и не брать из других паков.

```js
const icon = await figma.importComponentByKeyAsync('bc86688a3de1000114b8e293a06cba03cc0df337'); // Arrows / Arrow Left
const inst = icon.createInstance();
inst.children[0].fills = [figma.variables.setBoundVariableForPaint({type:'SOLID',color:{r:0,g:0,b:0}}, 'color', iconAccentVar)];
```

## Список

| Имя | node | Key | Где |
|---|---|---|---|
| Arrows / Arrow Left | `106:9` | `bc86688a3de1000114b8e293a06cba03cc0df337` | Назад: Onboarding header, «Back to log in», «Exit» |
| Arrows / Arrow Right | `106:17` | `5c82b7bfc62cbda97698d467f94cf3a0bbbaa599` | Вперёд: «Start test →», «Next» |
| Arrows / Chevron Down | `106:23` | `2e581cdf5a310e1587cca53d8d2e3c7274c99e21` | Селект (Input + Icon Right) |
| Arrows / Chevron Right | `106:29` | `9050de6559192742c685a72999123f1cb890e5d3` | List item Trailing=Chevron |
| Actions / Check | `106:35` | `d89414460c26fea6b9ce0480fc4b829d87b1eca8` | Выбранная Choice card, Status icon Success |
| Actions / Close | `106:43` | `8ec184a010dcdc1b836f18525a68a82ab11f9a1a` | Закрыть; Status icon Error |
| Actions / Eye | `106:51` | `fab8f773f481d6b2049799fbf5976ae505691897` | Пароль показан |
| Actions / Eye Off | `106:63` | `6ac3d56bfd96a4923737b83227fbf807083f5819` | Пароль скрыт (по умолчанию) |
| Actions / Menu | `106:73` | `0dc572f4bff359267238a175f8a3061f902e285c` | Мобильный Header, гость |
| Actions / Flag | `106:81` | `0e14ee7d70ad14168fb618740928122bc56800a0` | Отметить вопрос |
| Actions / Log Out | `106:91` | `b1b73dbb9515f9fbd89cdecb5a17112d04011a26` | Выход из аккаунта |
| Skills / Headphones | `106:97` | `fdfbb6cd1fbd846d7bce535129bad937e0e3f3b3` | Listening |
| Skills / Book | `106:105` | `1760547f193931750527878246d337300cd4ef07` | Reading; таб Practice |
| Skills / Pencil | `106:113` | `e4eb0ebcd11ccb2ae20f8b7a84d497dbc42af294` | Writing; редактирование |
| Skills / Mic | `106:123` | `9d3b424df74eb4aa5fcf3f19dc51fd85d917c039` | Speaking |
| Status / Flame | `106:129` | `da99a59b15a3da455bfaffd589c8e857fad2544c` | Серия дней (Badge Streak) |
| Time / Clock | `106:137` | `ea16e31df3e4972c30cf84fe8d7bd931f0cd081b` | Таймер теста |
| Navigation / Home | `106:145` | `9c9c9abcfc3d79079c7b03894b178dbe3f2b3fab` | Таб Home |
| Navigation / Calendar | `106:157` | `dc22ebade3f2a5d038f71940c60ff9f344392560` | Таб My plan; поле даты |
| Navigation / Chart | `106:169` | `977252c8d905cb9f99bb3f12a3653898dd1e6fdb` | Таб Progress |
| Navigation / User | `106:177` | `c22c84dbe6f1049c010e4bf804dc9af30d9e884e` | Таб Profile |
| Navigation / Help | `106:187` | `d4338727d094d868a9ef5fa342ad914a7eb58403` | Help |
