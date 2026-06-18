# 🚀 Hyperbolic AI Gateway

Proxy local + CLI interativa para chamar modelos open-source via [Hyperbolic API](https://hyperbolic.ai).  
Deploy no Dell PowerEdge T140 — compatível com OpenAI SDK.

## Arquitetura

```
┌─────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  CLI (hyper) │────▸│  FastAPI Gateway  │────▸│  Hyperbolic API │
│  OpenAI SDK  │     │  :8100           │     │  hyperbolic.xyz │
│  Secretária  │     │                  │     │                 │
│  EndoAI      │     │  • Auth local    │     │  DeepSeek V3/R1 │
└─────────────┘     │  • Stats/logs    │     │  Qwen 3/2.5     │
                    │  • Streaming     │     │  Llama 3.1/3.3  │
                    │  • Alias resolve │     │  GPT-OSS        │
                    └──────────────────┘     └─────────────────┘
```

## Instalação rápida

```bash
git clone <repo> && cd hyperbolic-gateway
chmod +x install.sh
./install.sh
```

## CLI

```bash
# Chat interativo
hyper

# Com modelo específico (alias)
hyper -m deepseek-r1
hyper -m qwen-coder
hyper -m llama-405b

# Pergunta rápida
hyper --ask "Explique resistência à insulina em termos simples"

# Com system prompt
hyper -s "Você é um especialista em endocrinologia"

# Listar modelos
hyper --list
```

### Comandos interativos

| Comando | Descrição |
|---------|-----------|
| `/model <alias>` | Trocar modelo |
| `/models` | Listar modelos |
| `/system <msg>` | Definir system prompt |
| `/temp 0.3` | Ajustar temperatura |
| `/tokens 8192` | Ajustar max tokens |
| `/clear` | Limpar conversa |
| `/save` | Salvar conversa |
| `/info` | Info do modelo atual |
| `/help` | Comandos |

## API Server

```bash
# Iniciar manualmente
python server.py --host 0.0.0.0 --port 8100

# Via systemd (pós install.sh)
sudo systemctl start hyperbolic-gateway
```

### Uso com OpenAI SDK (Python)

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://127.0.0.1:8100/v1",
    api_key="sua-local-key",  # ou vazio se não configurou LOCAL_KEY
)

# Chat
resp = client.chat.completions.create(
    model="deepseek-ai/DeepSeek-V3",  # ou alias: "deepseek-v3"
    messages=[{"role": "user", "content": "Olá!"}],
)
print(resp.choices[0].message.content)

# Streaming
for chunk in client.chat.completions.create(
    model="deepseek-r1",  # alias funciona!
    messages=[{"role": "user", "content": "Explique MoE"}],
    stream=True,
):
    print(chunk.choices[0].delta.content or "", end="")
```

### Uso com curl

```bash
curl http://127.0.0.1:8100/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek-v3",
    "messages": [{"role": "user", "content": "Olá!"}],
    "stream": false
  }'
```

### Endpoints

| Endpoint | Método | Descrição |
|----------|--------|-----------|
| `/v1/chat/completions` | POST | Chat completion |
| `/v1/models` | GET | Lista modelos |
| `/v1/aliases` | GET | Mapa alias → modelo |
| `/health` | GET | Health check |
| `/stats` | GET | Estatísticas de uso |

## Aliases de modelos

| Alias | Modelo completo |
|-------|----------------|
| `deepseek-v3` | deepseek-ai/DeepSeek-V3 |
| `deepseek-r1` | deepseek-ai/DeepSeek-R1 |
| `qwen-coder` | Qwen/Qwen2.5-Coder-32B-Instruct |
| `qwen-72b` | Qwen/Qwen2.5-72B-Instruct |
| `qwen3-235b` | Qwen/Qwen3-235B-A22B |
| `llama-405b` | meta-llama/Meta-Llama-3.1-405B-Instruct |
| `llama-70b` | meta-llama/Meta-Llama-3.1-70B-Instruct |
| `llama-8b` | meta-llama/Meta-Llama-3.1-8B-Instruct |
| `gpt-oss-120b` | openai/gpt-oss-120b |

## Integração com Secretária Virtual

```python
from hyperbolic_client import HyperbolicClient

client = HyperbolicClient(default_model="deepseek-ai/DeepSeek-V3")

# Ou via proxy local
# client = HyperbolicClient(base_url="http://127.0.0.1:8100/v1")

resposta = client.quick_ask(
    "Paciente perguntou sobre tireoide. Gere resposta educada.",
    model="deepseek-v3",
)
```

## Estrutura

```
hyperbolic-gateway/
├── hyperbolic_client.py   # Biblioteca cliente (sync + async)
├── cli.py                 # CLI interativa
├── server.py              # FastAPI proxy server
├── install.sh             # Script de instalação
├── requirements.txt       # Dependências Python
├── .env.example           # Template de configuração
├── hyperbolic-gateway.service  # Systemd unit
└── README.md
```
