---
name: veiculo_gravame-mcp
description: Skill da REST API do Gravame do Veículo na MCP.AI: 1 endpoint em /api/veiculo_gravame. Verifica se um veículo tem gravame (financiamento ou alienação fiduciária ativa) a partir da placa ou do chassi, com tipo, número do contrato e situação. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago. Autentique com workspace API key (sk_live) gerada em app.mcp.ai/settings/api-keys. Use quando o usuário pedir algo coberto pelos endpoints.
---

# Gravame do Veículo — REST API skill

Você tem acesso à **Gravame do Veículo** REST API na MCP.AI.

> Verifica se um veículo tem gravame (financiamento ou alienação fiduciária ativa) a partir da placa ou do chassi, com tipo, número do contrato e situação. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago.

## Base URL

```
https://api.mcp.ai/api/veiculo_gravame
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
curl -X POST https://api.mcp.ai/api/veiculo_gravame/consultar \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{"Placa":"..."}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/veiculo_gravame/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (1)

#### `veiculo_gravame_consultar`

Verifica se um veículo tem gravame (financiamento ou alienação fiduciária ativa) a partir da placa ou do chassi, com tipo, número do contrato e situação. _(POST /api/veiculo_gravame/consultar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `Placa` | string | Sim | Placa do veículo (ex.: ABC1D23). Informe a placa ou o chassi. |
| `Chassi` | string | Não | Opcional. Chassi do veículo, quando não tiver a placa. |
| `completo` | boolean | Não | Opcional. Por padrão (false) listas longas vêm resumidas aos primeiros itens, com a contagem total preservada. Use true para a resposta COMPLETA na mesma consulta. |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_veiculo_gravame` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).
