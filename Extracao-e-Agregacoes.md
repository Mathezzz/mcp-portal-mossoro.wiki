# Extração, Agregações e Transparência em Erros

O princípio central deste MCP é **nunca repassar payloads brutos gigantes ao modelo de IA**. Toda filtragem, soma, consolidação contábil, detecção de anomalias e truncamento ocorre em Python/`pandas` antes de responder, evitando estouro de contexto e alucinações aritméticas.

---

## 1. Fontes de Dados e Resiliência HTTP

O servidor consome 3 fontes HTTP ao vivo (sem banco de dados intermediário) via `httpx.AsyncClient` com pool de conexões:

| Fonte | URL Base | Método | Retry Automático |
|---|---|---|---|
| **API REST e-Publica** | `https://transparencia.e-publica.net:443/epublica-portal/rest/mossoro/api/v1` | `GET` | 3 tentativas para `404, 429, 500, 502, 503, 504`, timeout e erro de rede |
| **SAPL Câmara Municipal** | `https://sistema.mossoro.rn.leg.br/...` | `POST` / `GET` | 3 tentativas para `429, 500, 502, 503, 504`, com `User-Agent` + `Referer` |
| **Portal de Obras** | `https://prefeiturademossoro.com.br/transparencia/obras` | `GET` | 3 tentativas para `429, 500, 502, 503, 504`, com `User-Agent` + `Referer` |

- **Fallback de Encoding**: A API e-Publica e os portais HTML às vezes retornam bytes em `iso-8859-1` mesmo sem declarar. O cliente tenta `utf-8` e faz fallback automático para `iso-8859-1`.
- **Cache TTL em Memória**: Respostas são cacheadas em memória (`CACHE_TTL_SECONDS=300` por padrão) para evitar re-downloads repetidos de payloads grandes (como `/despesa` e `/obras`). O campo `cache_hit: true | false` na resposta informa exatamente se o dado veio do cache.
- **Paralelismo**: `get_comparativo_receita_despesa` busca `/receita` e `/despesa` em paralelo via `asyncio.gather`.

---

## 2. Regras de Agregação e Consolidação Contábil

### Receita (`/receita`)
- Considera **apenas** movimentos com `tipoMovimento == "Arrecadação de receita"`.
- **Receita Bruta**: soma dos movimentos cuja `tipoReceita` **não** começa com `"Redutora"`.
- **Deduções** (ex.: FUNDEB): soma dos movimentos cuja `tipoReceita` **começa** com `"Redutora"` (valores já negativos na API).
- **Receita Líquida**: `receita_bruta_total + deducoes_total`.

### Despesa (`/despesa`) — Regra Anti-Dupla Contagem
- **Nunca** soma `empenho.valor` com `listMovimentos`. Todos os totais vêm exclusivamente da classificação de `listMovimentos[].tipoMovimento`:
  - **Empenhado**: `Emissão de empenho`, `Empenho em liquidação`
  - **Liquidado**: `Liquidação de empenho`
  - **Pago**: `Pagamento de empenho`, `Pagamento de restos a pagar`
  - **Restos a Pagar**: inscrições de restos a pagar
  - **Anulado**: anulações e estornos
- Na tool `buscar_empenhos_despesa`, além da lista truncada, é retornado `agregado_filtrado` com os totais somados de **todos** os empenhos que bateram no filtro.

### Auditoria de Despesas (`get_despesa_auditoria`)
Avalia deterministicamente 6 categorias de anomalias:
1. `empenhos_duplicados`
2. `pagamento_sem_liquidacao`
3. `empenhos_sem_pagamento`
4. `pagamento_acima_do_empenho`
5. `restos_inscritos_sem_pagamento`
6. `anulacoes`

### Licitações (`/licitacao`) e Contratos (`/contrato`)
- **Licitações**: extrai vencedores de `listItens[].listVencedores[]` (`situacao == "Vencedor"`), resumindo objeto e valores.
- **Contratos**: distingue `valor_parcela` (`contrato.valorTotal`) de `valor_total_itens` (soma de `listItens[].valorTotal`), evitando subestimar contratos parcelados.

### Obras Públicas (`/transparencia/obras`)
- Extrai a tabela HTML (15 colunas) e aplica `check_obra_delay_deterministic` para sinalizar obras paralisadas sem previsão ou com vigência vencida em execução.

---

## 3. Transparência em Erros, Limites e Rastreabilidade

### Envelope Padrão de Resposta
Toda tool retorna obrigatoriamente:
- `consultado_em`: timestamp ISO-8601 no fuso `America/Sao_Paulo`
- `tempo_resposta_ms`: tempo real de execução em milissegundos
- `quantidade_registros`: quantidade de itens efetivamente retornados na resposta
- `resultados_truncados`: `true` se o total ultrapassou o teto (`200` para listagens, `500` para receitas)
- `cache_hit`: `true | false`
- `url`: URL(s) exata(s) consultada(s) na fonte

### Validação de Integridade (`integrity_check`)
Nas análises de receita e despesa, o servidor compara `len(registros)` com `totalRegistros` da API e verifica se o exercício fiscal bate com as datas dos movimentos (`OK`, `WARNING_TRUNCATED_PAYLOAD`, `WARNING_YEAR_MISMATCH`).

### Erros Acionáveis (`ToolError`)
- Parâmetros inválidos (`MM/AAAA`, `DD/MM/AAAA`, intervalo invertido, SAPL fora de mês único, `limite < 1`) retornam `ToolError` (`isError: true`) com mensagem clara em pt-BR explicando **qual campo falhou** e **como corrigir**.
- Falhas HTTP da origem (ex.: `403`, `500`, timeout após 3 tentativas) retornam `ToolError` informando o código HTTP e a URL afetada, sem stack traces crus.
- Rate limit excedido no transporte HTTP retorna HTTP `429` com JSON explicativo.
