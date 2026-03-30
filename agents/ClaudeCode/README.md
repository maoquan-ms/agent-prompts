

## How to Run Local LLMs with Claude Code ?

Refer to [this guide](https://unsloth.ai/docs/basics/claude-code) for detailed instructions on how to run local LLMs with Claude Code.


- check the local llm server

```bash
curl --location 'http://0.0.0.0:30000/v1/models' 

curl --location 'http://0.0.0.0:30000/v1/chat/completions' \
--header 'Content-Type: application/json' \
--data '{
      "model": "Qwen3.5-4B",
      "messages": [
        {
          "role": "user",
          "content": "hi"
        }
      ],
      "stream": true
    }
'
```



- install claude code

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

- configure claude code

```bash
export ANTHROPIC_BASE_URL="http://localhost:30000"
export ANTHROPIC_API_KEY='sk-123'
```

`~/.claude/settings.json`

```json
{
  "promptSuggestionEnabled": false,
  "env": {
    "CLAUDE_CODE_ENABLE_TELEMETRY": "0",
    "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1",
    "CLAUDE_CODE_ATTRIBUTION_HEADER" : "0"
  },
  "attribution": {
    "commit": "",
    "pr": ""
  },
  "plansDirectory" : "./plans",
  "prefersReducedMotion" : true,
  "terminalProgressBarEnabled" : false,
  "effortLevel" : "high"
}
```

- run local llms with claude code

```bash
claude --model openai/Qwen3.5-4B
```
