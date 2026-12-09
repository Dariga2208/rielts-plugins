# Стрелки в секции сценария

Без стрелок секция читается как галерея, а не как сценарий. В файле
дизайна новую стрелку скриптом не создать: `figma.createConnector`
там недоступен. Можно только клонировать стрелку, которая уже лежит
в файле.

## Образец

Образец — стрелка, вставленная из FigJam в файл Rielts
(fileKey `eqGHSfkpjFV5dH2n0bqiGF`) на служебную страницу **_service**.
Образец уже лежит: CONNECTOR `134:27` на странице _service (ELBOWED,
без подписи — тип линии и подпись клон получает в коде).
Если его удалили, вставить заново, один раз руками:

1. Открыть доску FigJam со схемой фичи и выделить любую стрелку.
2. Скопировать: Cmd+C (на Windows Ctrl+C).
3. Открыть файл Rielts, страницу _service, вставить: Cmd+V.

Нет стрелки в файле — не рисовать линию вектором и не пропускать
стрелки: попросить пользователя вставить образец по шагам выше.

## Правила

1. Каждый переход схемы — одна стрелка. Подпись — та же, что на
   стрелке в FigJam.
2. Из правого края экрана в левый край следующего. При паре тем —
   из светлого экрана в тёмный следующей пары (в Rielts тема одна).
3. Переход в следующий ряд — вертикальная стрелка снизу вверх:
   BOTTOM → TOP.
4. Линия прямая (STRAIGHT), толщина 4, наконечник только на конце.
5. Цвет — токен, который видно и на фоне секции, и на экране:
   в Rielts `accent/strong` (violet/700, scope STROKE_COLOR).
6. Стрелка не идёт через экраны. Есть диагональ через ряд — сначала
   переставьте экраны.
7. Имя слоя: «Стрелка · <подпись>». Клон сохраняет имя образца,
   его нужно заменить.

## Код

```js
// образец: стрелка, вставленная из FigJam в этот файл
let src = null;
for (const p of figma.root.children) {
  await p.loadAsync();
  src = p.findAllWithCriteria({ types: ['CONNECTOR'] })[0];
  if (src) break;
}
if (!src) throw new Error('Нет стрелки: вставьте одну из FigJam');

const a = src.clone();
section.appendChild(a);
a.connectorStart = { endpointNodeId: from.id, magnet: 'RIGHT' };
a.connectorEnd   = { endpointNodeId: to.id,   magnet: 'LEFT' };
a.connectorLineType = 'STRAIGHT';
a.connectorStartStrokeCap = 'NONE';
a.connectorEndStrokeCap = 'ARROW_LINES';
a.strokeWeight = 4;
// у образца из FigJam без подписи шрифт пустой ({family: ''}) —
// loadFontAsync на нём падает; задай шрифт подписи явно
const f = a.text.fontName;
if (f === figma.mixed || !f.family) {
  await figma.loadFontAsync({ family: 'Inter', style: 'Medium' });
  a.text.fontName = { family: 'Inter', style: 'Medium' };
} else {
  await figma.loadFontAsync(f);
}
a.text.characters = 'нажал «Оплатить»';
a.name = 'Стрелка · нажал «Оплатить»';
```

Цвет по токену (в файле Rielts — локальная переменная, в другом файле —
`importVariableByKeyAsync` по ключу из tokens.md):

```js
const strong = (await figma.variables.getLocalVariablesAsync('COLOR'))
  .find(v => v.name === 'accent/strong');
a.strokes = [figma.variables.setBoundVariableForPaint(
  { type: 'SOLID', color: { r: 0, g: 0, b: 0 } }, 'color', strong)];
```

Переход в следующий ряд: `magnet: 'BOTTOM'` у начала и `magnet: 'TOP'` у конца.

## Ловушка

Удаление экрана удаляет и стрелки, привязанные к нему. Сначала
перевяжите стрелку на новый экран (connectorStart, connectorEnd),
потом удаляйте старый.
