# Rielts plugins

Плагин для Claude Code с двумя скиллами:

- **rielts-brainstorm** — брейншторм продукта: от идеи к брифу фичи
  (`features/<фича>/brief.md`) и блок-схеме экранов в FigJam.
- **rielts-design** — сборка макетов в Figma на дизайн-системе Rielts,
  в том числе секции сценария по брифу и схеме (дорожки, подписи, стрелки).

## Установка

    /plugin marketplace add Dariga2208/rielts-plugins
    /plugin install rielts@rielts-plugins

После установки перезапустите Claude Code. Скиллы срабатывают сами:
брейншторм — на идею или новую фичу, дизайн — на сборку экрана,
выбор компонента или токена, раскладку сценария по брифу.

Для работы с файлом нужен подключённый Figma MCP (`/plugin` → Figma, или
`claude mcp add --transport http figma https://mcp.figma.com/mcp`).

## Обновление

    /plugin marketplace update rielts-plugins
    /plugin update rielts@rielts-plugins

После обновления перезапустите Claude Code.
