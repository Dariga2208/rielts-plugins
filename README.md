# Rielts plugins

Плагин `rielts` для Claude Code: четыре скилла, которые ведут от идеи
до экранов в Figma для мобайла и веба.

| # | Скилл | Откуда | Что делает | Результат |
|---|---|---|---|---|
| 1 | **product-brainstorming** | Anthropic, [knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins), Apache 2.0 | разбирает проблему и несколько решений, помогает выбрать одно | одно направление |
| 2 | **grilling** | Matt Pocock, [skills](https://github.com/mattpocock/skills), MIT | задаёт вопросы раундами с рекомендуемым ответом, пока все решения не приняты | согласованные решения |
| 3 | **idea-to-flow** | свой | превращает решения в бриф и блок-схему экранов | `features/<фича>/brief.md` и доска FigJam |
| 4 | **rielts-design** (flow to design) | свой | собирает экраны на дизайн-системе Rielts по брифу и схеме | две секции в Figma: mobile и web |

Скиллы 1 и 2 скопированы без изменений, их лицензии лежат рядом
(`skills/product-brainstorming/LICENSE`, `skills/grilling/LICENSE`).

## Установка

    /plugin marketplace add Dariga2208/rielts-plugins
    /plugin install rielts@rielts-plugins

После установки перезапустите Claude Code.

Для работы с файлом нужен подключённый Figma MCP (`/plugin` → Figma, или
`claude mcp add --transport http figma https://mcp.figma.com/mcp`).

## Путь от идеи до макета

Откройте Claude Code в папке продукта (там будут лежать брифы) и
отправьте по очереди в одном чате:

1. «Давай брейншторм. … Фича: <фича>.» — выберите одно направление.
2. «Устрой мне grilling по этому направлению.» — отвечайте, пока вопросов не останется.
3. «Преврати наши решения в бриф и блок-схему. Фича: <фича>.»
4. «Собери экраны для мобайла и веба по features/<фича>/brief.md и схеме в FigJam. Файл: <ссылка>.»

## Обновление

    /plugin marketplace update rielts-plugins
    /plugin update rielts@rielts-plugins

После обновления перезапустите Claude Code.
