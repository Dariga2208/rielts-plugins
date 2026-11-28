# Rielts plugins

Скилл для Claude Code: сборка макетов в Figma на дизайн-системе Rielts.

## Установка

    /plugin marketplace add Dariga2208/rielts-plugins
    /plugin install rielts@rielts-plugins

После установки перезапустите Claude Code. Скилл срабатывает сам,
когда речь идёт о сборке экрана, выборе компонента или токена.

Для работы с файлом нужен подключённый Figma MCP (`/plugin` → Figma, или
`claude mcp add --transport http figma https://mcp.figma.com/mcp`).

## Обновление

    /plugin marketplace update rielts-plugins
    /plugin update rielts@rielts-plugins
