# Rielts — переменные, моды, стили

Файл **Rielts**, fileKey `eqGHSfkpjFV5dH2n0bqiGF`.

Ключи — только в **других** файлах. В самом файле Rielts бери локальные: `getLocalVariablesAsync()` + поиск по имени, иначе появятся удалённые дубли.

```js
// ДРУГОЙ файл: импорт из библиотеки по ключу
const v = await figma.variables.importVariableByKeyAsync('d25723f5b0b3148b0df817697c9eb886deacb5db'); // text/primary
node.fills = [figma.variables.setBoundVariableForPaint({type:'SOLID',color:{r:0,g:0,b:0}}, 'color', v)];
node.setBoundVariable('paddingLeft', spaceVar);              // числа: padding, itemSpacing, радиусы, height
await node.setTextStyleIdAsync((await figma.importStyleByKeyAsync(styleKey)).id);
text.fills = [/* text/* переменная */];                     // стиль не хранит цвет — ставь всегда

// мода платформы на корневом фрейме экрана — в ДРУГОМ файле id коллекции и мод другие:
const margin = await figma.variables.importVariableByKeyAsync('e1dcc1756e46853fb50bbbc637733afe520c2322'); // layout/margin
const platform = await figma.variables.getVariableCollectionByIdAsync(margin.variableCollectionId);
frame.setExplicitVariableModeForCollection(platform, platform.modes.find(m => m.name === 'Mobile').modeId);

// ФАЙЛ Rielts: локальная коллекция
// getVariableCollectionByIdAsync('VariableCollectionId:105:82'), Mobile '105:3', Desktop '105:4'
```

## Коллекции

| Коллекция | Key | Моды | Назначение |
|---|---|---|---|
| Primitives | `cb2573d4d79882d80d6c675f0f5d0b72abd1dbc9` | Value | палитра; скрыта от публикации, напрямую **не используется** |
| Theme | `0951a29dd223c7c6e7f45a76c2551ec98008b096` | Light | все цвета в макетах (тёмной темы нет) |
| Scale | `f2921b83da821c1891fa9837ee1dabe338b7ade4` | Value | отступы, радиусы, толщина рамок |
| Platform | `620eb239a30ca6203d89622da8be9eabfbb7f6da` | Mobile (`105:3`) · Desktop (`105:4`) | высоты контролов, отступ экрана, размеры заголовков |

## Theme · Light (алиасы на Primitives)

| Переменная | Key | Значение | Scopes | Описание |
|---|---|---|---|---|
| text/primary | `d25723f5b0b3148b0df817697c9eb886deacb5db` | → gray/950 #000000 | TEXT_FILL | Основной текст, заголовки, подписи кнопок |
| text/secondary | `9bc984031d84474fa39efd321ca00aae1af944f3` | → gray/500 #7F7C7C | TEXT_FILL | Подзаголовки, мета, подсказки, placeholder |
| text/accent | `913da0bdfbc30cd8f3880d0fccd9fcdbac3eafc5` | → violet/700 #4C22F4 | TEXT_FILL | Ссылки, крупные числа (6.5, 12 days), таймер |
| text/on-accent | `79d920350beae2efa4a9c976aabd4571918535e1` | → gray/950 | TEXT_FILL | Текст на accent/default (Primary — чёрный, не белый) |
| text/inverse | `6b60ac8f3b9663b6d98b3a63b70cc1f5873a0d7f` | → gray/0 #FFFFFF | TEXT_FILL | Текст на accent/strong |
| text/error | `8bc887f2ebb2d03bef302e3f1a8996d1dce19899` | → red/700 #AE2933 | TEXT_FILL | Ошибки, Log out |
| text/success | `bebafbd40aaf3b3a8924b4589bbc29ecdcd96635` | → green/600 #4E9574 | TEXT_FILL | Успех |
| text/warning | `c596fd5081680522c436981881020c173b699af6` | → orange/700 #9A5A1A | TEXT_FILL | На status/warning-bg |
| text/info | `6a847c9fd4a4db00be5d03d52ff9516fa8ead173` | → blue/700 #1F5FA8 | TEXT_FILL | Информационный бейдж |
| surface/page | `914e8d2bda7c113259e3002ab4fa81638eba42a7` | → gray/0 | FRAME_FILL, SHAPE_FILL | Фон экрана |
| surface/card | `3be47eeb82fe19e2da0fed9a56d8e1781642301f` | → gray/0 | FRAME_FILL, SHAPE_FILL | Карточки, поля, Secondary, чипы |
| surface/subtle | `3b1d9a9105d002805cf1ffa92f70e2d403a2f7c8` | → violet/50 #F6F2FA | FRAME_FILL, SHAPE_FILL | Шапка профиля, приглушённые зоны |
| surface/selected | `273806f34172122cf03476013a78708d2ad8c010` | → violet/100 #E8E3FA | FRAME_FILL, SHAPE_FILL | Выбранное, активная навигация, «Today’s plan» |
| surface/disabled | `46fbbb68f608cece4eb85fd0f306292590137016` | → violet/200 #D9D4EF | FRAME_FILL, SHAPE_FILL | Отключённая кнопка, отвеченный вопрос |
| surface/highlight | `a4618b8b109f12e9249da0fb33959e17b50f156d` | → yellow/100 #FFFACA | FRAME_FILL, SHAPE_FILL | Подсветка, флаг, рекомендация, совет |
| surface/streak | `67cfc74cebd2f2a5b0099d82b28af2ce80bf9392` | → pink/100 #FBDDEA | FRAME_FILL, SHAPE_FILL | Бейдж серии, аватар |
| surface/skill-listening | `3b1ab237f6bea1dca479dd3052b0bb73e1a0f722` | → violet/100 | FRAME_FILL, SHAPE_FILL | Карточка Listening |
| surface/skill-reading | `00cf24caf41d640c7470f32ea3dc8a5d6a6c683b` | → green/100 #D5F1E4 | FRAME_FILL, SHAPE_FILL | Карточка Reading |
| surface/skill-writing | `b945aaa92934d8d17662abbf0e65bebdce08e28d` | → orange/100 #FFE6D4 | FRAME_FILL, SHAPE_FILL | Карточка Writing |
| surface/skill-speaking | `addfc6da0668eb2ea5d1ffa28cd38282f3404e19` | → blue/100 #D6E8FB | FRAME_FILL, SHAPE_FILL | Карточка Speaking |
| decor/violet | `b4ddad61d51c8f94b1133e7eadf28461b95c9dc7` | → violet/100 | FRAME_FILL, SHAPE_FILL | Декоративный круг |
| decor/green | `5df62ddb0b59c581f7c6ebf3eea148648bf72138` | → green/100 | FRAME_FILL, SHAPE_FILL | Декоративный круг |
| decor/peach | `7ecd348f645281052e9e6f390a1c318c815c0faa` | → orange/100 | FRAME_FILL, SHAPE_FILL | Декоративный круг |
| decor/blue | `f74d78587985fcecca4c3e3330c00dbf034d1af3` | → blue/100 | FRAME_FILL, SHAPE_FILL | Декоративный круг |
| decor/pink | `9af05466756d9c47c992570ec3a4dd61f2ae866d` | → pink/100 | FRAME_FILL, SHAPE_FILL | Декоративный круг |
| accent/default | `1ce076291d165bca51d2da08dc25988ba57c84c0` | → violet/300 #A793F7 | FRAME_FILL, SHAPE_FILL | Primary-кнопка, график, точки таймлайна |
| accent/hover | `937b29f380906e08eac0ec23727399a2dfc51cbd` | → violet/500 #7A5CF3 | FRAME_FILL, SHAPE_FILL | Primary Hover/Pressed |
| accent/strong | `98e4ea869e009c4e1b9ffa5e51007e07dc474b76` | → violet/700 | FRAME_FILL, SHAPE_FILL, STROKE_COLOR | Текущий вопрос, Progress Strong, Switch On |
| border/default | `0f06ad95ddeac0e584558e7168e74359985ef4fd` | → violet/200 | STROKE_COLOR | Карточки, Choice card, Chip, разделители |
| border/strong | `41f4c1966bb2c978a19a4e116327c6f9e5e4b768` | → violet/300 | STROKE_COLOR | Поля, Secondary-кнопка |
| border/focus | `f207508249475d8656ba6042d596dc4fd9fe4981` | → violet/700 | STROKE_COLOR | Фокус, выбранное |
| border/error | `d8db7e80b673488aac48cb55e590433d52d02c42` | → red/700 | STROKE_COLOR | Ошибка |
| icon/primary | `29ff9e36b55ec22a9b8d3c7a821c1b2b3bf2ef16` | → gray/950 | SHAPE_FILL, STROKE_COLOR | Иконки по умолчанию |
| icon/secondary | `7525035bb9eda63ff3bb2e48da871d0fdd78675e` | → gray/500 | SHAPE_FILL, STROKE_COLOR | Глаз, шеврон, неактивный таб |
| icon/accent | `35f843bd5a626de96da6e28d999a4a9b503937c1` | → violet/700 | SHAPE_FILL, STROKE_COLOR | Галочка, огонёк, таймер, активный таб |
| status/success | `4b68478d5e3acbd36e94715001a6ede5838ce878` | → green/600 | FRAME_FILL, SHAPE_FILL, STROKE_COLOR | Знак успеха |
| status/success-bg | `c09d903eb6298c24e17f0699792e3bc5892450c0` | → green/100 | FRAME_FILL, SHAPE_FILL | Фон успеха |
| status/warning-bg | `6bd4c6687d951672ec4baa6a761b83b8a54f5691` | → orange/100 | FRAME_FILL, SHAPE_FILL | Фон предупреждения |
| status/error | `5ea1b4c41d0b403f8a0250480833a7fcfcb0eaa9` | → red/700 | FRAME_FILL, SHAPE_FILL, STROKE_COLOR | Знак ошибки |
| status/error-bg | `187006e83616527b2903f35db6b9ac2ca5937ce4` | → red/100 #FDE4E6 | FRAME_FILL, SHAPE_FILL | Фон ошибки, алерт |
| status/info-bg | `e6b643db68668092810d83fa9b9760705f95a425` | → blue/100 | FRAME_FILL, SHAPE_FILL | Информационный фон |

## Scale · Value

| Переменная | Key | Значение | Scopes |
|---|---|---|---|
| space/0 | `be38686ec2b1a5ca469e4bf86faace0cc0921767` | 0 | GAP |
| space/4 | `f5bcc95921bcced0f1162cf4c1d52b867f69bd4f` | 4 | GAP |
| space/8 | `49d6a5020784fefdf5bf10397a3ecaf735879ebf` | 8 | GAP |
| space/12 | `81c9b8f41549a24eab6e7d33363e1733247bc9e8` | 12 | GAP |
| space/16 | `27079aa0c3e782da1b64efbade24352f1bcca181` | 16 | GAP |
| space/20 | `a9b4ba109ce75780fdab1a6722fa6b200e73e146` | 20 | GAP |
| space/24 | `8c2cfe770dfa961e6eca0bdf19ced238bff01a7f` | 24 | GAP |
| space/32 | `638ce70b82519d7b0bc5957c3a44fc6b6c1456f0` | 32 | GAP |
| space/48 | `a3491066472af3dc17da35e7527cbd4cdadf8339` | 48 | GAP |
| space/64 | `d0bceb614b74449e0003685c16bf9e3a27dfce36` | 64 | GAP |
| radius/sm | `854bfb60bc484ba16060940c465b5a7f745afdf3` | 8 | CORNER_RADIUS — номер вопроса, бейдж, столбики графика |
| radius/md | `9b52b4d53cda76f1285daeef83a176a6b3243c54` | 10 | CORNER_RADIUS — контролы M, чипы |
| radius/lg | `a1edc833b0927633c231553edf2f08e2610b3b14` | 15 | CORNER_RADIUS — контролы L, поля, Choice card, Stat card |
| radius/xl | `70f7f250a27d5bee0f1baf8f3b3f74547985cf6e` | 20 | CORNER_RADIUS — карточки-блоки экрана |
| radius/full | `45b90089edd4bb128ec2c1ca4bf5ffb294b7cade` | 999 | CORNER_RADIUS — аватар, Switch, пилюли |
| stroke/default | `e930a584742c4677a0ff6d1569485d61f26b1899` | 1 | STROKE_FLOAT — разделители |
| stroke/strong | `a92428a6f7e0e68cd5fd8d53805cf9fbb8a7c1e5` | 2 | STROKE_FLOAT — рамки карточек и полей |

## Platform · Mobile | Desktop

| Переменная | Key | Mobile | Desktop | Scopes |
|---|---|---|---|---|
| size/control-s | `936ce20a81d2a9a61467af0e8c7d31c7f66e14b4` | 36 | 32 | WIDTH_HEIGHT |
| size/control-m | `562c7dfc4abe6c13e49a996a80b286b218066b02` | 44 | 40 | WIDTH_HEIGHT |
| size/control-l | `dde5da85a32f18168007db7aac0602d0a73190c4` | 52 | 64 | WIDTH_HEIGHT |
| layout/margin | `e1dcc1756e46853fb50bbbc637733afe520c2322` | 16 | 64 | GAP — боковой отступ экрана |
| layout/tab-bar | `0e966b7ba2a6aaa161059e0dff71aea328e12284` | 72 | 0 | WIDTH_HEIGHT — высота `tab-bar-offset` под закреплённым Tab bar |
| layout/content-max | `4b5d25a98e7c41c860486ac9c90bc3bc08335606` | 343 | 560 | WIDTH_HEIGHT — колонка форм/онбординга |
| type/h1/size · line | `17be3e9f19fa11af64774259de53c772b300e21f` · `57e660b5a69a442629822d9a9a20a4cb6a9f8321` | 32 / 40 | 52 / 60 | FONT_SIZE · LINE_HEIGHT |
| type/h2/size · line | `ceaed3447d1883ca1894e41a8bdd54385654fe06` · `06a0648b0b692a29fe4b65e8e0a6eb0d817facf3` | 28 / 36 | 36 / 44 | FONT_SIZE · LINE_HEIGHT |
| type/h3/size · line | `c77aa3d49be99e16889e71d63c4915d71ba368a0` · `28f8a5a3357c65de1aa667de96e81e0354618bce` | 18 / 24 | 20 / 28 | FONT_SIZE · LINE_HEIGHT |
| type/body-l/size · line | `e272792b063decc9cc14a1e6f8a95d8ec11f47cd` · `17aac9a426226d502f46f9a14d0b64eba62ba1c6` | 16 / 24 | 20 / 28 | FONT_SIZE · LINE_HEIGHT |
| type/label-l/size · line | `efba36c887764a96df87c35a54bde15a2965e02e` · `42f9b607d28d1dc484e3234ffdb92a3f47a3b30f` | 16 / 24 | 20 / 28 | FONT_SIZE · LINE_HEIGHT |

## Primitives (не использовать напрямую)

violet/50 #F6F2FA · violet/100 #E8E3FA · violet/200 #D9D4EF · violet/300 #A793F7 · violet/500 #7A5CF3 · violet/700 #4C22F4 · gray/0 #FFFFFF · gray/500 #7F7C7C · gray/950 #000000 · green/100 #D5F1E4 · green/600 #4E9574 · orange/100 #FFE6D4 · orange/700 #9A5A1A · blue/100 #D6E8FB · blue/700 #1F5FA8 · pink/100 #FBDDEA · yellow/100 #FFFACA · red/100 #FDE4E6 · red/700 #AE2933

HEX здесь только для сверки. В макет — всегда Theme-переменная.

## Текстовые стили

| Стиль | Key | Шрифт | Mobile | Desktop | Где |
|---|---|---|---|---|---|
| Heading/H1 | `6e99497648fbd8b3fc74652970641a7cc85f5594` | Newsreader SemiBold | 32/40 | 52/60 | заголовок экрана (через компонент Heading) |
| Heading/H2 | `7fc8c624f37af2e780cedad8b87f062a2b052c1a` | Newsreader SemiBold | 28/36 | 36/44 | крупные значения, таймер, заголовок карточки-акцента |
| Heading/H3 | `3a43ec8fb1c26cc1e7890823c55aa1e0a6e7870e` | Manrope Bold | 18/24 | 20/28 | заголовок карточки/блока |
| Body/L | `95e2795d6932f485673db836399dd119793a8b12` | Manrope Regular | 16/24 | 20/28 | подзаголовок экрана |
| Body/M | `1fc9d3d75973e97b5034d1cd96ef44968939e178` | Manrope Regular | 16/24 | 16/24 | основной текст, пассаж, вопрос |
| Body/S | `dd3a41ea414232900f59e2c52f99358d7de00480` | Manrope Regular | 14/20 | 14/20 | описание, мета, подсказка |
| Label/L | `848054725aeea7e589f084de8b3dc8d98b4318b9` | Manrope SemiBold | 16/24 | 20/28 | кнопка L |
| Label/M | `e3e9b18d636379c9d2bd4e4f8a9f616d59910036` | Manrope SemiBold | 16/24 | 16/24 | кнопка M, чип, лейбл поля, ссылка |
| Caption | `9551a974ba7d22d1f8541ae2b14602a4e2f6186c` | Manrope SemiBold | 12/16 | 12/16 | бейдж, подпись графика, мелкая мета |

Шрифты: перед записью текста `await figma.loadFontAsync({family:'Newsreader',style:'SemiBold'})`, Manrope Regular / SemiBold / Bold. Стиль пишется `SemiBold` (без пробела).

## Эффекты

| Стиль | Key | Значение |
|---|---|---|
| Shadow/Raised | `5aaf857a87ada456e522b81bceefbecd89c0e3b8` | Drop shadow 0 / 4, blur 4, #000 25% — уже внутри Button Primary/Secondary; вручную не добавлять |
