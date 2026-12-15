# Deploy e Operação

## Execução Local

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ".[dev]"
Copy-Item .env.example .env

# Testes
powershell -ExecutionPolicy Bypass -File scripts\test.ps1

# Transporte stdio (Claude Desktop / Codex local)
.\.venv\Scripts\python.exe -m mcp_mossoro.server --transport stdio

# Transporte HTTP stateless
.\.venv\Scripts\python.exe -m mcp_mossoro.server --transport http --port 8080
```

## Deploy no Google Cloud Run

```powershell
gcloud run deploy mcp-portal-mossoro `
  --source . `
  --region southamerica-east1 `
  --platform managed `
  --allow-unauthenticated `
  --max-instances 2 `
  --concurrency 80 `
  --memory 512Mi `
  --set-env-vars "MCP_TRANSPORT=http,LOG_FORMAT=json,LOG_LEVEL=INFO,REQUEST_TIMEOUT_SECONDS=60,CACHE_TTL_SECONDS=300,RATE_LIMIT_PER_MINUTE=60"
```

## Logging e Proteção

- **Local (`LOG_FORMAT=auto` fora do Cloud Run)**: logs em `stderr` e arquivo rotativo em `logs/mcp_mossoro.log` (nunca em `stdout`).
- **Produção (`LOG_FORMAT=json` / `K_SERVICE`)**: JSON estruturado em `stderr` ingerido automaticamente pelo **Google Cloud Logging**.
- **Rate Limit**: `IpRateLimitMiddleware` limita requisições por IP (`RATE_LIMIT_PER_MINUTE=60`), retornando HTTP `429` em caso de abuso.
