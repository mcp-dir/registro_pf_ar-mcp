# Instalação rápida

Dados Cadastrais PF (Argentina) é um servidor MCP remoto hospedado em `https://api.mcp.ai/p_registro_pf_ar`. Você não baixa nem roda nada localmente — só aponta seu cliente pra essa URL.

A auth acontece em runtime: clientes com **OAuth 2.1** (Claude Desktop, Cursor, VS Code recentes) abrem o browser na 1ª chamada (magic-link). Clientes sem OAuth recebem a tool `authenticate` — abra `https://app.mcp.ai/agent-auth`, faça login, copie o JWT e cole no chat.

---

## Claude (Web e Desktop)

[➕ Abrir no Claude e conectar](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

Manual: [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Adicionar conector personalizado** → `Dados Cadastrais PF (Argentina)` / `https://api.mcp.ai/p_registro_pf_ar`.

Config file (legado): `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) ou `%APPDATA%\Claude\claude_desktop_config.json` (Windows):

```json
{ "mcpServers": { "registro_pf_ar": { "type": "http", "url": "https://api.mcp.ai/p_registro_pf_ar" } } }
```

## Cursor

[➕ Instalar no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=registro_pf_ar&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9yZWdpc3Ryb19wZl9hciJ9)

`.cursor/mcp.json`:
```json
{ "mcpServers": { "registro_pf_ar": { "url": "https://api.mcp.ai/p_registro_pf_ar" } } }
```

## VS Code (Copilot Chat)

[➕ Instalar no VS Code](vscode:mcp/install?name=registro_pf_ar&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_registro_pf_ar%22%7D)

`.vscode/mcp.json`:
```json
{ "servers": { "registro_pf_ar": { "type": "http", "url": "https://api.mcp.ai/p_registro_pf_ar" } } }
```

## Outros clientes MCP

Qualquer cliente com **MCP over HTTP**. URL fixa:

```
https://api.mcp.ai/p_registro_pf_ar
```

Dúvidas? [registro_pf_ar@mcp.ai](mailto:registro_pf_ar@mcp.ai)
