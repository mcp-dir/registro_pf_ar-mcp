# Dados Cadastrais PF (Argentina)

### Dados Cadastrais PF (Argentina) for Claude, ChatGPT and AI agents

Registration data for an individual in Argentina from the DNI. Platform-hosted, no credentials, pay per query with prepaid credit.

- 📊 **1 tool**
- 🔒 **Read-only**
- 💬 **Works with any MCP client**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Magic-link login (no password)**

[Portuguese version](README.md) · [Full docs (PT-BR)](docs/)

---

## One-click install

### Claude (Web and Desktop)

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

Manual: [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → name `Dados Cadastrais PF (Argentina)`, URL `https://api.mcp.ai/p_registro_pf_ar`.

### Cursor

[➕ Install in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=registro_pf_ar&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9yZWdpc3Ryb19wZl9hciJ9)

### VS Code (Copilot Chat)

[➕ Install in VS Code](vscode:mcp/install?name=registro_pf_ar&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_registro_pf_ar%22%7D)

### Any other MCP-over-HTTP client

```
https://api.mcp.ai/p_registro_pf_ar
```

---

## 1 tool

| Tool | Description |
|---|---|
| `registro_pf_ar_consultar` | Dados cadastrais de uma pessoa física na Argentina a partir do DNI. |

---

## Pricing

See [docs/precos.md](docs/precos.md) (PT-BR).

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_registro_pf_ar` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
