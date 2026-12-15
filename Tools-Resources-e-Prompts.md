# Tools, Resources e Prompts

## 1. MCP Tools (15 ferramentas `readOnlyHint=True`)

- **Receita**:
  - `get_receita_detalhada` — Receitas por código com quebra mensal (`MM/AAAA`)
  - `get_receita_analise` — Receita bruta, deduções, líquida e `integrity_check` (`MM/AAAA`)
- **Despesa e Orçamento**:
  - `buscar_empenhos_despesa` — Busca filtrada + `agregado_filtrado` (`MM/AAAA`)
  - `get_despesa_analise` — Resumo geral por função e secretaria (`MM/AAAA`)
  - `get_despesa_auditoria` — 6 categorias de anomalias + top 10 credores (`MM/AAAA`)
  - `get_maiores_credores` — Ranking por valor pago (`MM/AAAA`)
  - `get_despesa_por_funcao` — Gastos por função orçamentária (`MM/AAAA`)
  - `get_despesa_por_secretaria` — Gastos por secretaria/unidade gestora (`MM/AAAA`)
  - `get_despesa_orcamentaria_analise` — Visão macro por função e programa (`MM/AAAA`)
- **Transversais**:
  - `get_comparativo_receita_despesa` — Receita vs despesa em paralelo (`MM/AAAA`)
  - `get_licitacoes` — Processos licitatórios resumidos + vencedores (`DD/MM/AAAA`)
  - `get_contratos` — Contratos resumidos + `valor_total_itens` (`DD/MM/AAAA`)
- **Câmara Municipal (SAPL)**:
  - `get_indicacoes_vereadores` — Matérias protocoladas por mês calendário (`DD/MM/AAAA`)
- **Obras Públicas**:
  - `get_obras` — Listagem atualizada com filtros e alertas de atraso
  - `check_obra_delay` — Avaliação determinística de atraso/paralisação

## 2. MCP Resources (9 recursos)

- `mossoro://transparencia/escopo-e-limitacoes` — Escopo da API e política LGPD (`/pessoal` removido)
- `mossoro://camara/vereadores` — Lista dos 22 vereadores atuais, `cod_parlamentar` e instruções de filtro
- `mossoro://camara/vereadores/{cod_parlamentar}` — Dados e biografia oficial do vereador no SAPL
- `mossoro://camara/tipos-materia` — Códigos de matérias legislativas (`IND`, `REQ`, `PDL` etc.)
- `mossoro://cidade/pracas` — Praças de Mossoró e nomes populares
- `mossoro://cidade/pontos-turisticos` — Pontos turísticos e eventos culturais
- `mossoro://cidade/populacao` — Dados demográficos (IBGE)
- `mossoro://cidade/empreendimentos` — Perfil de empreendimentos locais
- `mossoro://cidade/industrias` — Principais indústrias (sal marinho, petróleo/gás, fruticultura etc.)

## 3. MCP Prompts (1 prompt)

- `assistente_portal_transparencia` — Instruções de roteamento, formatos de data, pt-BR, BRL e LGPD.
