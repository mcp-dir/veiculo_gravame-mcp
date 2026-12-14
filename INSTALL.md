# Instalação rápida

Gravame do Veículo é um servidor MCP remoto hospedado em `https://api.mcp.ai/p_veiculo_gravame`. Você não baixa nem roda nada localmente — só aponta seu cliente pra essa URL.

A auth acontece em runtime: clientes com **OAuth 2.1** (Claude Desktop, Cursor, VS Code recentes) abrem o browser na 1ª chamada (magic-link). Clientes sem OAuth recebem a tool `authenticate` — abra `https://app.mcp.ai/agent-auth`, faça login, copie o JWT e cole no chat.

---

## Claude (Web e Desktop)

[➕ Abrir no Claude e conectar](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

Manual: [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Adicionar conector personalizado** → `Gravame do Veículo` / `https://api.mcp.ai/p_veiculo_gravame`.

Config file (legado): `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) ou `%APPDATA%\Claude\claude_desktop_config.json` (Windows):

```json
{ "mcpServers": { "veiculo_gravame": { "type": "http", "url": "https://api.mcp.ai/p_veiculo_gravame" } } }
```

## Cursor

[➕ Instalar no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=veiculo_gravame&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF92ZWljdWxvX2dyYXZhbWUifQ==)

`.cursor/mcp.json`:
```json
{ "mcpServers": { "veiculo_gravame": { "url": "https://api.mcp.ai/p_veiculo_gravame" } } }
```

## VS Code (Copilot Chat)

[➕ Instalar no VS Code](vscode:mcp/install?name=veiculo_gravame&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_veiculo_gravame%22%7D)

`.vscode/mcp.json`:
```json
{ "servers": { "veiculo_gravame": { "type": "http", "url": "https://api.mcp.ai/p_veiculo_gravame" } } }
```

## Outros clientes MCP

Qualquer cliente com **MCP over HTTP**. URL fixa:

```
https://api.mcp.ai/p_veiculo_gravame
```

Dúvidas? [veiculo_gravame@mcp.ai](mailto:veiculo_gravame@mcp.ai)
