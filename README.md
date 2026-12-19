# Marg MCP — Self-Hosted Deployment

> Official self-hosted deployment stack for **Marg MCP**: Enterprise-grade observability, distributed tracing, and diagnostic intelligence for AI agents.

[![Docker Image](https://img.shields.io/badge/Docker-GHCR-blue?logo=docker)](https://github.com/falakrana?tab=packages)
[![Python SDK](https://img.shields.io/pypi/v/marg-sdk.svg?color=blue&logo=pypi)](https://pypi.org/project/marg-sdk/)
[![License](https://img.shields.io/badge/License-Apache--2.0-green.svg)](LICENSE)

---

## ⚡ Quickstart (1 Command)

Start the entire platform (PostgreSQL, Backend API, and Web Dashboard) in the background:

```bash
docker compose up -d
```

That's it! Your platform is now running:
- 🖥️ **Web Dashboard**: [http://localhost:80](http://localhost:80)
- 🔌 **Ingestion API**: `http://localhost:8000`
- 📚 **Swagger Docs**: [http://localhost:8000/docs](http://localhost:8000/docs)

To stop the platform:
```bash
docker compose down
```

---

## 🤖 Connect Your AI Agents (Python)

Integration takes **no code changes** for most apps. Pick the lightest option that fits.

### 1. Install the SDK
```bash
pip install marg-sdk                 # add extras if you like: "marg-sdk[openai,anthropic,groq,langchain,mcp]"
```

### 2. Create a project + API key (once)
The ingestion API needs a project API key. One command creates both and prints a single
connection string (DSN):

```bash
marg setup --admin-token <MARG_ADMIN_TOKEN> --project my-project-name --write-env
# -> MARG_DSN=http://<api_key>@localhost:8000/default   (also written to ./.env)
```

`MARG_ADMIN_TOKEN` is the value in this repo's `.env` (default from `docker-compose.yml`:
`admin_secret_token_123` — change it for anything beyond local use). The SDK reads real
environment variables, so load `.env` with your shell or dotenv tool, or just export it:

```bash
export MARG_DSN="http://<api_key>@localhost:8000/default"     # PowerShell: $env:MARG_DSN="..."
```

### 3. Turn tracing on — choose one

| Option | What you do | Best for |
|---|---|---|
| **Zero code** | `marg-run python agent.py` | existing apps, quick trials |
| **One line** | `import marg_sdk; marg_sdk.init()` at startup | apps you can edit |
| **Explicit spans** | decorators (see below) | custom code, fine-grained control |

**Zero code** — OpenAI, Anthropic, Groq, LangChain/LangGraph and MCP calls are traced automatically:
```bash
marg-run python agent.py              # one run per top-level call
marg-run --session python agent.py    # whole script = one run (recommended for scripts)
marg-run uvicorn app:app              # servers: leave --session off
```

**One line**:
```python
import marg_sdk
marg_sdk.init()          # reads MARG_DSN / MARG_* env vars; auto-instruments installed libraries
```

Check your setup any time with `marg init` (detects frameworks, pings the backend).
Disable everywhere with `MARG_DISABLED=1`; skip library patching with `MARG_AUTO_INSTRUMENT=false`.

### Advanced: explicit instrumentation (optional)
Only needed for code that auto-instrumentation can't see:

```python
import marg_sdk
from marg_sdk import observe_agent, observe_tool, observe_llm

marg_sdk.init()          # optional: decorators initialise the SDK from env vars on first use

@observe_tool(name="web_search")
def search(query: str):
    return f"Results for: {query}"

@observe_llm(model="gpt-4o")
def call_llm(prompt: str):
    return "Analysis complete."

@observe_agent("research-agent")
def run_agent(task: str):
    search(task)
    return call_llm(task)

if __name__ == "__main__":
    run_agent("Evaluate market trends for AI agents")
    print("Trace delivered! Open http://localhost:80 to inspect.")
```

### Environment variables (SDK)

| Variable | Purpose | Default |
|---|---|---|
| `MARG_DSN` | `http://<api_key>@host:port/<project_id>` (sets the next three) | — |
| `MARG_API_ENDPOINT` (alias `MARG_API_URL`) | Backend URL | `http://localhost:8000` |
| `MARG_API_KEY` | Project API key (from `marg setup`) | — |
| `MARG_PROJECT_ID` | Project id | `default` |
| `MARG_AGENT_ID` | Agent id for runs without an explicit one | function / script name |
| `MARG_AUTO_INSTRUMENT` | `false` to disable library patching | `true` |
| `MARG_DISABLED` | `1` = SDK does nothing (no threads, no network) | off |

---

## 🌐 Any Language via OpenTelemetry (no Marg SDK)

The backend speaks **OTLP/HTTP** at `POST /v1/traces` (protobuf or JSON, gzip supported). Any
app already using OpenTelemetry — Node.js, Go, Java, .NET, Python — can send traces with
three environment variables. Create a key first (`marg setup ...`, it prints these lines too):

```bash
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:8000
export OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
export OTEL_EXPORTER_OTLP_HEADERS="Authorization=Bearer%20<api_key>"
```

Use any instrumentation that emits the OpenTelemetry **GenAI semantic conventions**
(`gen_ai.*`), e.g. `opentelemetry-instrumentation-openai-v2` or OpenLLMetry.

| OpenTelemetry span | Becomes in Marg |
|---|---|
| one trace | one run (`run_id` = trace id; agent = `gen_ai.agent.name` or `service.name`) |
| `gen_ai.operation.name` = `chat` / `text_completion` / `generate_content` / `embeddings` | LLM call (model, provider, tokens, duration, errors) |
| `execute_tool` / `gen_ai.tool.name` | tool call |
| `invoke_agent` | agent span |
| root span ends (OK / ERROR) | run completed / failed |
| HTTP, DB and other spans | ignored (used only for timing and nesting) |

Prompt and completion text is **never** stored. Limitations: only `gen_ai.*` attributes are
understood (OpenInference `llm.*` is not), and a span whose parent arrived in an earlier
export attaches to the run root. A drop-in LLM / MCP proxy mode is not part of this release.

---

## ⚙️ Configuration (Optional)

To customize ports, passwords, or enable the AI Diagnostic Assistant:

1. Copy the environment template:
   ```bash
   cp .env.example .env
   ```
2. Edit `.env` to configure your values:
   - **Custom Ports**: `MARG_HTTP_PORT=3000`, `MARG_PORT=8000`
   - **AI Diagnostic Assistant**: Set `DIAGNOSTIC_LLM_PROVIDER=groq` and `DIAGNOSTIC_LLM_API_KEY=gsk_...`
   - **External Database**: Supply your own Neon, Supabase, or AWS RDS URL in `MARG_DATABASE_URL`.
3. Restart containers:
   ```bash
   docker compose up -d
   ```
