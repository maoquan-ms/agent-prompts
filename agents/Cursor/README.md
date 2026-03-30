

## How to Run Local LLMs within Cursor?

Connection to private IP is blocked by Cursor, so we use ngrok to forward the local llm server to public, and then configure the API key and base URL in Cursor.

- foward the local llm server to public with ngrok

```
# https://ngrok.com/download/linux
ngrok http 30000

curl --location 'http://0.0.0.0:30000/v1/models' 

curl --location 'https://estefana-unaspersive-foxily.ngrok-free.dev/v1/chat/completions' \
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


- configure cursor
Add Models => API Keys (OpenAI API Key, Overwrite OpenAI Base URL)

```text
Model: Qwen3.5-4B
API Key: sk-123
Base URL: https://estefana-unaspersive-foxily.ngrok-free.dev/v1
```