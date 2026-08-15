---
name: registro_pf_ar-mcp
description: Skill da REST API do Dados Cadastrais PF (Argentina) na MCP.AI: 1 endpoint em /api/registro_pf_ar. Dados cadastrais de uma pessoa física na Argentina a partir do DNI. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago. Autentique com workspace API key (sk_live) gerada em app.mcp.ai/settings/api-keys. Use quando o usuário pedir algo coberto pelos endpoints.
---

# Dados Cadastrais PF (Argentina) — REST API skill

Você tem acesso à **Dados Cadastrais PF (Argentina)** REST API na MCP.AI.

> Dados cadastrais de uma pessoa física na Argentina a partir do DNI. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago.

## Base URL

```
https://api.mcp.ai/api/registro_pf_ar
```

Todo endpoint é um **POST** na Base URL + o path abaixo. Os parâmetros vão no corpo JSON.

## Autenticação

Inclua em toda request:

```
Authorization: Bearer sk_live_...
Content-Type: application/json
```

> Gere sua chave em **https://app.mcp.ai/settings/api-keys** (workspace API key `sk_live_…`, não expira, revogável). Uma única chave serve pra todos os seus MCPs.

## Formato de resposta

```json
{ "ok": true, "tool": "<tool_id>", "result": <payload> }
```

## Exemplo cURL

```bash
curl -X POST https://api.mcp.ai/api/registro_pf_ar/consultar \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{"DNI":"..."}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/registro_pf_ar/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (1)

#### `registro_pf_ar_consultar`

Dados cadastrais de uma pessoa física na Argentina a partir do DNI. _(POST /api/registro_pf_ar/consultar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `DNI` | string | Sim | Parâmetro de consulta "DNI". |
| `completo` | boolean | Não | Opcional. Por padrão (false) listas longas vêm resumidas aos primeiros itens, com a contagem total preservada. Use true para a resposta COMPLETA na mesma consulta. |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_registro_pf_ar` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).
