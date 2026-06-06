# Merge Gateway Implement — Hermes Skill

A Hermes Agent skill that integrates the [Merge Gateway SDK](https://gateway.merge.dev) into existing Python or TypeScript/Node projects.

## What It Does

- Detects existing LLM SDK usage (OpenAI, Anthropic, LangChain, LiteLLM, Vercel AI SDK, etc.)
- Installs the Merge Gateway SDK (`merge-gateway-sdk` for Python, `merge-gateway-sdk` for Node)
- Migrates client constructors and API calls to Merge Gateway's unified format
- Converts model names to `provider/model` format (e.g., `openai/gpt-4o`)
- Sets up the `MERGE_GATEWAY_API_KEY` environment variable
- Generates a test script to verify the integration

## Install

Copy the skill to your Hermes skills directory:

```bash
cp -r skills/merge-gateway-implement ~/.hermes/skills/
```

## Usage

Once installed, ask Hermes to integrate Merge Gateway into a project:

```
Integrate Merge Gateway into my project at /path/to/project
```

Hermes will walk through the integration step by step:

1. **Detect stack** — scans for existing LLM SDK usage
2. **Set up credentials** — configures `MERGE_GATEWAY_API_KEY`
3. **Install SDK** — `pip3 install merge-gateway-sdk` or `npm install merge-gateway-sdk`
4. **Update code** — migrates client constructors and API calls
5. **Verify** — runs a test script to confirm it works

## Supported Stacks

| Language | SDKs Detected |
|---|---|
| Python | `openai`, `anthropic`, `langchain`, `litellm`, `boto3` (Bedrock), `google-generativeai` |
| TypeScript/Node | `openai`, `@anthropic-ai/sdk`, `langchain`, `litellm`, `@google/generative-ai`, `@azure/openai`, `ai`, `@ai-sdk/*` |

### Vercel AI SDK

If the project uses Vercel AI SDK (`ai` or `@ai-sdk/*`), the skill recommends `merge-gateway-ai-sdk-provider` instead — the AI SDK framework stays, only the provider changes.

## Model Name Mapping

| Before | After |
|---|---|
| `gpt-4o` | `openai/gpt-4o` |
| `gpt-4o-mini` | `openai/gpt-4o-mini` |
| `claude-sonnet-4-6-20250514` | `anthropic/claude-sonnet-4-6-20250514` |
| `gemini-1.5-pro` | `google/gemini-1.5-pro` |

## API Call Format

### Python

```python
# Before (OpenAI)
from openai import OpenAI
client = OpenAI(api_key=os.environ["OPENAI_API_KEY"])
response = client.chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user", "content": "Hello!"}],
)
print(response.choices[0].message.content)

# After (Merge Gateway)
from merge_gateway import MergeGateway
client = MergeGateway(api_key=os.environ["MERGE_GATEWAY_API_KEY"])
response = client.responses.create(
    model="openai/gpt-4o",
    input=[{"type": "message", "role": "user", "content": "Hello!"}],
)
print(response.output[0].content[0].text)
```

### TypeScript

```typescript
// Before (OpenAI)
import OpenAI from "openai";
const client = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });
const response = await client.chat.completions.create({
    model: "gpt-4o",
    messages: [{ role: "user", content: "Hello!" }],
});
console.log(response.choices[0].message.content);

// After (Merge Gateway)
import { MergeGateway } from "merge-gateway-sdk";
const client = new MergeGateway({ apiKey: process.env.MERGE_GATEWAY_API_KEY! });
const response = await client.responses.create({
    model: "openai/gpt-4o",
    input: [{ type: "message", role: "user", content: "Hello!" }],
});
console.log(response.output[0].content[0].text);
```

## License

MIT
