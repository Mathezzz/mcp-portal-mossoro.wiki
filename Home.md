# MCP Portal da Transparência de Mossoró/RN

Bem-vindo à Wiki oficial do **MCP Portal da Transparência de Mossoró/RN** (`mcp-portal-mossoro`).

Este servidor **Model Context Protocol (MCP)** em Python (**FastMCP**) conecta agentes de IA (Claude, Codex, entre outros) aos dados públicos da **Prefeitura Municipal de Mossoró/RN** e da **Câmara Municipal de Mossoró**, entregando informações **já validadas, agregadas e prontas para explicar ao cidadão**.

- **Endpoint Público (Cloud Run):** `https://mcp-portal-mossoro-807538770318.southamerica-east1.run.app/mcp`
- **Healthcheck:** `https://mcp-portal-mossoro-807538770318.southamerica-east1.run.app/ok`
- **Repositório:** `https://github.com/Mathezzz/mcp-portal-mossoro`

## Páginas da Wiki

1. [[Extração e Agregações|Extracao-e-Agregacoes]] — Como os dados são extraídos, consolidados (sem dupla contagem), truncados e como erros são reportados com transparência.
2. [[Tools, Resources e Prompts|Tools-Resources-e-Prompts]] — Catálogo completo das ferramentas, recursos de contexto e prompts disponíveis.
3. [[Deploy e Operação|Deploy-e-Operacao]] — Execução local (`stdio`/`http`), Cloud Run, rate limit e Cloud Logging.
