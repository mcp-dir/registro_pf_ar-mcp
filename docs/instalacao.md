# Instalação detalhada

Dados Cadastrais PF (Argentina) é um servidor MCP remoto. Aponte seu cliente pra `https://api.mcp.ai/p_registro_pf_ar`. Snippets rápidos: [INSTALL.md](../INSTALL.md).

| Cliente | URL | Auth |
|---|---|---|
| Claude Desktop | `https://api.mcp.ai/p_registro_pf_ar` | OAuth 2.1 ou agent-auth |
| Cursor | `https://api.mcp.ai/p_registro_pf_ar` | OAuth 2.1 ou agent-auth |
| VS Code (Copilot) | `https://api.mcp.ai/p_registro_pf_ar` | OAuth 2.1 ou agent-auth |

A config JSON é a mesma em todos: só a URL, sem headers.

## Desinstalar

Remova o bloco `mcpServers.registro_pf_ar` (ou `servers.registro_pf_ar` no VS Code) do config do cliente e reinicie.
