# LLM API Pricing

Per-token prices for GPT, Claude, Gemini, Grok, DeepSeek, Kimi, GLM, Qwen and other chat models, in USD per 1M input and output tokens. Every model below is served through ModAPI AI (modapi.ai), a cheap LLM API gateway with one OpenAI-compatible endpoint at `https://modapi.ai/v1`. The data is refreshed daily and is free to reuse under the MIT license.

- **Machine-readable data:** [`data/models.json`](data/models.json) and [`data/models.csv`](data/models.csv), with the fields `vendor`, `model`, `input`, `output`, `updated`.
- **Source:** the public pricing endpoint [`https://modapi.ai/api/pricing`](https://modapi.ai/api/pricing), which needs no API key. The live price list is at [modapi.ai/pricing](https://modapi.ai/pricing?utm_source=github&utm_medium=referral&utm_campaign=offsite_seo).
- **Update frequency:** a GitHub Action runs once a day and commits only when a price changes. The commit message lists every price that changed, so the [commit history](../../commits/main) is a price-change log.

## How prices are shown

- Prices are USD per 1M tokens, rounded to 4 significant digits, the same as modapi.ai/pricing.
- Each price is the model's official rate minus the discount of the cheapest public channel group that serves it (currently Tier_2, Tier_6, Tier_8 or Tier_9). ModPass member groups are not included.
- Where a model has tiered pricing by context length, the entry tier is shown.
- `updated` is the date the model's price last changed in this dataset.
- Embedding and rerank models are not included.

## Prices by vendor

Official rates, minus one flat discount per channel group. Routing fee $0.00. Compare groups at [modapi.ai/pricing](https://modapi.ai/pricing?utm_source=github&utm_medium=referral&utm_campaign=offsite_seo).

<!-- pricing:start -->
### OpenAI

50 models · live prices: [modapi.ai/pricing?search=gpt](https://modapi.ai/pricing?search=gpt&utm_source=github&utm_medium=referral&utm_campaign=offsite_seo)

| Model | Input $/1M | Output $/1M |
|---|---:|---:|
| `gpt-3.5-turbo` | $0.3 | $0.9 |
| `gpt-3.5-turbo-0125` | $0.3102 | $0.9306 |
| `gpt-4-turbo` | $6 | $18 |
| `gpt-4-turbo-2024-04-09` | $6 | $18 |
| `gpt-4.1` | $0.6 | $2.4 |
| `gpt-4.1-2025-04-14` | $0.6 | $2.4 |
| `gpt-4.1-mini` | $0.12 | $0.48 |
| `gpt-4.1-mini-2025-04-14` | $0.04 | $0.16 |
| `gpt-4o` | $0.25 | $1 |
| `gpt-4o-2024-05-13` | $0.5 | $1.5 |
| `gpt-4o-2024-08-06` | $0.75 | $3 |
| `gpt-4o-2024-11-20` | $0.75 | $3 |
| `gpt-4o-mini` | $0.045 | $0.18 |
| `gpt-4o-mini-2024-07-18` | $0.015 | $0.06 |
| `gpt-5` | $0.125 | $1 |
| `gpt-5-2025-08-07` | $0.125 | $1 |
| `gpt-5-codex` | $0.75 | $6 |
| `gpt-5-mini` | $0.075 | $0.6 |
| `gpt-5-mini-2025-08-07` | $0.075 | $0.6 |
| `gpt-5-nano` | $0.015 | $0.12 |
| `gpt-5-nano-2025-08-07` | $0.015 | $0.12 |
| `gpt-5.1` | $0.125 | $1 |
| `gpt-5.1-2025-11-13` | $0.125 | $1 |
| `gpt-5.2` | $0.525 | $4.2 |
| `gpt-5.4` | $0.75 | $4.5 |
| `gpt-5.4-mini` | $0.45 | $2.7 |
| `gpt-5.4-nano` | $0.06 | $0.375 |
| `gpt-5.4-nano-2026-03-17` | $0.18 | $1.125 |
| `gpt-5.4-pro` | $18 | $108 |
| `gpt-5.5` | $0.5 | $3 |
| `gpt-5.5-pro` | $27 | $162 |
| `gpt-5.6-luna` | $0.12 | $0.72 |
| `gpt-5.6-sol` | $0.5 | $3 |
| `gpt-5.6-terra` | $0.2 | $1.2 |
| `gpt-6-astra` | $1 | $5 |
| `gpt-6-luna` | $0.03 | $0.15 |
| `gpt-6-sol` | $0.2 | $1 |
| `gpt-6.1-sol` | $0.2 | $1 |
| `gpt-6.1-terra` | $0.1 | $0.5 |
| `gpt-6.2-astra` | $0.8 | $4 |
| `gpt-6.2-sol` | $0.2 | $1 |
| `gpt-chat-latest` | $0.6618 | $3.971 |
| `o1` | $1.5 | $6 |
| `o1-2024-12-17` | $1.5 | $6 |
| `o3` | $0.2 | $0.8 |
| `o3-2025-04-16` | $0.2 | $0.8 |
| `o3-mini` | $0.11 | $0.44 |
| `o3-mini-2025-01-31` | $0.11 | $0.44 |
| `o4-mini` | $0.11 | $0.44 |
| `o4-mini-2025-04-16` | $0.33 | $1.32 |

### Alibaba (Qwen)

24 models · live prices: [modapi.ai/pricing?search=qwen](https://modapi.ai/pricing?search=qwen&utm_source=github&utm_medium=referral&utm_campaign=offsite_seo)

| Model | Input $/1M | Output $/1M |
|---|---:|---:|
| `qwen-flash` | $0.03 | $0.24 |
| `qwen-max` | $0.96 | $3.84 |
| `qwen-plus` | $0.24 | $0.72 |
| `qwen-plus-2025-12-01` | $0.24 | $0.72 |
| `qwen-plus-character` | $0.3 | $0.84 |
| `qwen3-vl-plus` | $0.12 | $0.96 |
| `qwen3.5-122b-a10b` | $0.24 | $1.92 |
| `qwen3.5-27b` | $0.18 | $1.44 |
| `qwen3.5-35b-a3b` | $0.15 | $1.2 |
| `qwen3.5-397b-a17b` | $0.36 | $2.16 |
| `qwen3.5-plus` | $0.24 | $1.44 |
| `qwen3.5-plus-2026-02-15` | $0.24 | $1.44 |
| `qwen3.6-27b` | $0.54 | $3.24 |
| `qwen3.6-35b-a3b` | $0.2232 | $1.337 |
| `qwen3.6-plus` | $0.45 | $2.7 |
| `qwen3.6-plus-2026-04-02` | $0.45 | $2.7 |
| `qwen3.7-max` | $1.5 | $4.5 |
| `qwen3.7-plus` | $0.36 | $1.44 |
| `qwen3.8-27b` | $0.45 | $2.7 |
| `qwen3.8-max` | $1.2 | $3.6 |
| `qwen3.8-max-0902` | $1.2 | $3.6 |
| `qwen3.8-omni-flash` | $0.09 | $0.282 |
| `qwen4-max` | $0.9 | $2.7 |
| `qwq-32b` | $1.537 | $4.612 |

### Anthropic

19 models · live prices: [modapi.ai/pricing?search=claude](https://modapi.ai/pricing?search=claude&utm_source=github&utm_medium=referral&utm_campaign=offsite_seo)

| Model | Input $/1M | Output $/1M |
|---|---:|---:|
| `claude-fable-5` | $3 | $15 |
| `claude-fable-5-1` | $3 | $15 |
| `claude-fable-5-2` | $2.4 | $12 |
| `claude-haiku-4-5` | $7.5 | $37.5 |
| `claude-haiku-4-5-20251001` | $0.3 | $1.5 |
| `claude-haiku-5-5` | $0.03 | $0.15 |
| `claude-opus-4-5` | $22.5 | $112.5 |
| `claude-opus-4-5-20251101` | $1.5 | $7.5 |
| `claude-opus-4-6` | $1.5 | $7.5 |
| `claude-opus-4-7` | $1.5 | $7.5 |
| `claude-opus-4-8` | $0.5 | $2.5 |
| `claude-opus-5` | $1.5 | $7.5 |
| `claude-opus-5-5` | $0.4 | $2 |
| `claude-sonnet-4` | $22.5 | $112.5 |
| `claude-sonnet-4-20250514` | $0.9 | $4.5 |
| `claude-sonnet-4-5` | $22.5 | $112.5 |
| `claude-sonnet-4-6` | $0.9 | $4.5 |
| `claude-sonnet-5` | $0.6 | $3 |
| `claude-sonnet-5-5` | $0.2 | $1 |

### Google

17 models · live prices: [modapi.ai/pricing?search=gemini](https://modapi.ai/pricing?search=gemini&utm_source=github&utm_medium=referral&utm_campaign=offsite_seo)

| Model | Input $/1M | Output $/1M |
|---|---:|---:|
| `gemini-3-flash-preview` | $0.3 | $1.8 |
| `gemini-3.1-flash-lite` | $0.075 | $0.45 |
| `gemini-3.1-flash-lite-preview` | $0.15 | $0.9 |
| `gemini-3.5-flash` | $0.45 | $2.7 |
| `gemini-3.5-flash-lite` | $0.18 | $1.5 |
| `gemini-3.8-flash` | $0.45 | $2.25 |
| `gemini-4-argon` | $1.2 | $6 |
| `gemini-4-carbon` | $1.2 | $6 |
| `gemini-4-carbon-high` | $22.5 | $90 |
| `gemini-4-carbon-low` | $22.5 | $90 |
| `gemini-4-carbon-medium` | $22.5 | $90 |
| `gemini-4-hydrogen` | $0.45 | $2.25 |
| `gemini-4-hydrogen-high` | $22.5 | $90 |
| `gemini-4-hydrogen-low` | $22.5 | $90 |
| `gemini-4-hydrogen-medium` | $22.5 | $90 |
| `gemini-4-hydrogen-xhigh` | $22.5 | $90 |
| `gemini-4-neon` | $0.9 | $4.5 |

### Zhipu (GLM)

8 models · live prices: [modapi.ai/pricing?search=glm](https://modapi.ai/pricing?search=glm&utm_source=github&utm_medium=referral&utm_campaign=offsite_seo)

| Model | Input $/1M | Output $/1M |
|---|---:|---:|
| `glm-4-airx` | $0.886 | $3.544 |
| `glm-4-long` | $0.0886 | $0.3544 |
| `glm-5` | $0.3544 | $1.595 |
| `glm-5.1` | $0.5316 | $2.126 |
| `glm-5.2` | $0.84 | $2.64 |
| `glm-5.3` | $0.84 | $2.64 |
| `glm-5.3-flash` | $0.045 | $0.15 |
| `glm-5.4` | $0.84 | $2.64 |

### ByteDance

6 models · live prices: [modapi.ai/pricing?search=bytedance](https://modapi.ai/pricing?search=bytedance&utm_source=github&utm_medium=referral&utm_campaign=offsite_seo)

| Model | Input $/1M | Output $/1M |
|---|---:|---:|
| `doubao-seed-2-0-code-preview-260215` | $0.4253 | $2.126 |
| `doubao-seed-2-0-lite-260215` | $0.07974 | $0.4784 |
| `doubao-seed-2-0-pro-260215` | $0.4253 | $2.126 |
| `doubao-seed-2-1-pro-260628` | $1.171 | $5.854 |
| `doubao-seed-2-1-pro-260915` | $0.8064 | $4.032 |
| `doubao-seed-2-1-turbo-260628` | $0.45 | $2.25 |

### Moonshot (Kimi)

6 models · live prices: [modapi.ai/pricing?search=kimi](https://modapi.ai/pricing?search=kimi&utm_source=github&utm_medium=referral&utm_campaign=offsite_seo)

| Model | Input $/1M | Output $/1M |
|---|---:|---:|
| `kimi-k2-0711-preview` | $0.465 | $1.86 |
| `kimi-k2.5` | $0.4078 | $2.141 |
| `kimi-k2.6` | $0.57 | $2.4 |
| `kimi-k2.7-code` | $0.57 | $2.4 |
| `kimi-k3` | $1.8 | $9 |
| `kimi-k3.1-pro` | $1.2 | $6 |

### xAI

5 models · live prices: [modapi.ai/pricing?search=grok](https://modapi.ai/pricing?search=grok&utm_source=github&utm_medium=referral&utm_campaign=offsite_seo)

| Model | Input $/1M | Output $/1M |
|---|---:|---:|
| `grok-4.3` | $0.75 | $1.5 |
| `grok-4.5` | $0.2 | $0.6 |
| `grok-4.6` | $0.2 | $0.6 |
| `grok-4.7` | $0.2 | $0.6 |
| `grok-4.7-build-fast` | $0.4 | $1.2 |

### MiniMax

4 models · live prices: [modapi.ai/pricing?search=minimax](https://modapi.ai/pricing?search=minimax&utm_source=github&utm_medium=referral&utm_campaign=offsite_seo)

| Model | Input $/1M | Output $/1M |
|---|---:|---:|
| `MiniMax-M2.5` | $0.18 | $0.72 |
| `MiniMax-M3` | $0.18 | $0.72 |
| `MiniMax-M3.1-Flash` | $0.09 | $0.36 |
| `MiniMax-M4` | $0.48 | $1.86 |

### DeepSeek

3 models · live prices: [modapi.ai/pricing?search=deepseek](https://modapi.ai/pricing?search=deepseek&utm_source=github&utm_medium=referral&utm_campaign=offsite_seo)

| Model | Input $/1M | Output $/1M |
|---|---:|---:|
| `deepseek-v3-1` | $0.4457 | $1.337 |
| `deepseek-v4-pro` | $0.792 | $2.376 |
| `deepseek-v4.1-flash` | $0.18 | $0.72 |

### Hunyuan

2 models · live prices: [modapi.ai/pricing?search=hunyuan](https://modapi.ai/pricing?search=hunyuan&utm_source=github&utm_medium=referral&utm_campaign=offsite_seo)

| Model | Input $/1M | Output $/1M |
|---|---:|---:|
| `hy4-flash` | $0.063 | $0.2529 |
| `hy4-preview` | $0.5004 | $1.501 |

### Xiaomi

2 models · live prices: [modapi.ai/pricing?search=mimo](https://modapi.ai/pricing?search=mimo&utm_source=github&utm_medium=referral&utm_campaign=offsite_seo)

| Model | Input $/1M | Output $/1M |
|---|---:|---:|
| `mimo-v2.6-flash` | $0.084 | $0.168 |
| `mimo-v2.6-pro` | $0.261 | $0.522 |
<!-- pricing:end -->

## Use any of these models with an OpenAI-compatible client

Create a key at [modapi.ai/keys](https://modapi.ai/keys?utm_source=github&utm_medium=referral&utm_campaign=offsite_seo), then point your client at `https://modapi.ai/v1`. Use a model ID from the tables as `model`. Existing OpenAI code works by changing `base_url` and the key.

### curl

```bash
curl https://modapi.ai/v1/chat/completions \
  -H "Authorization: Bearer $MODAPI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "gpt-5.4-nano", "messages": [{"role": "user", "content": "Hello"}]}'
```

### Python (openai SDK)

```python
import os
from openai import OpenAI

client = OpenAI(base_url="https://modapi.ai/v1", api_key=os.environ["MODAPI_API_KEY"])
reply = client.chat.completions.create(
    model="deepseek-v4.1-flash",
    messages=[{"role": "user", "content": "Hello"}],
)
print(reply.choices[0].message.content)
```

### Claude Code

Claude Code speaks Anthropic's Messages API rather than the OpenAI format, so it uses the Anthropic-format endpoint at the root URL:

```bash
export ANTHROPIC_BASE_URL="https://modapi.ai"
export ANTHROPIC_AUTH_TOKEN="your-modapi-api-key"
export ANTHROPIC_MODEL="claude-sonnet-5-5"
export ANTHROPIC_DEFAULT_HAIKU_MODEL="claude-haiku-5-5"
claude
```

## Why a key per project helps

Each ModAPI key can have its own model allowlist, IP allowlist, spending quota, expiry date and channel group, so a key in a CI job or on a teammate's laptop can reach only what it should. Pin a channel group to a key and its discount never moves.

## Run the update yourself

```bash
python scripts/update.py
```

It needs only the Python standard library.

## License

[MIT](LICENSE). The data is provided as is. Always check [modapi.ai/pricing](https://modapi.ai/pricing?utm_source=github&utm_medium=referral&utm_campaign=offsite_seo) before relying on a price.
