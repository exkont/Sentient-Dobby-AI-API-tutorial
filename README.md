# Fireworks AI Chat Integration for Dobby Mini

This README provides a clear guide for integrating with the Fireworks AI Chat API using the `dobby-mini-unhinged-plus-llama-3-1-8b` model. It includes setup, configuration, code examples, best practices, and advanced usage patterns.

---

## 1. Prerequisites

- **API Key**: Obtain your API key from the Fireworks AI dashboard.
- **Secure Storage**: Store the key securely (e.g., via environment variables).

---

## 2. API Endpoint

```http
POST https://api.fireworks.ai/inference/v1/chat/completions
```
([docs.fireworks.ai](https://docs.fireworks.ai/api-reference/post-chatcompletions))

---

## 3. Request Structure (cURL Example)

```bash
curl -X POST https://api.fireworks.ai/inference/v1/chat/completions   -H "Authorization: Bearer $FIREWORKS_API_KEY"   -H "Content-Type: application/json"   -d '{
    "model": "accounts/sentientfoundation-serverless/models/dobby-mini-unhinged-plus-llama-3-1-8b",
    "messages": [
      { "role": "system", "content": "You are an AI DeFi Assistant." },
      { "role": "user", "content": "Suggest strategies for staking 100 USDC for 30 days." }
    ],
    "max_tokens": 4096,
    "temperature": 0.6,
    "top_p": 1,
    "top_k": 40,
    "frequency_penalty": 0,
    "presence_penalty": 0,
    "stop": null,
    "prompt_truncate_len": 1500
  }'
```

---

## 4. JavaScript / TypeScript Example

```ts
import fetch from 'node-fetch';

const API_URL = 'https://api.fireworks.ai/inference/v1/chat/completions';
const MODEL_ID = 'accounts/sentientfoundation-serverless/models/dobby-mini-unhinged-plus-llama-3-1-8b';

async function callDobby(payload: {
  token: string;
  amount: string;
  goal: 'staking' | 'farming' | 'dex_liquidity';
  duration: string;
}) {
  const systemPrompt = [
    'You are an AI DeFi Assistant.',
    'Reply ONLY with valid minified JSON following the predefined type.',
    `Language: ${payload.language || 'en'}.`,
  ].join('\n');

  const userPrompt = `User params: token=${payload.token}, amount=${payload.amount}, goal=${payload.goal}, duration=${payload.duration}.`;

  const response = await fetch(API_URL, {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${process.env.FIREWORKS_API_KEY}`,
      'Content-Type': 'application/json',
      'Accept': 'application/json',
    },
    body: JSON.stringify({
      model: MODEL_ID,
      messages: [
        { role: 'system', content: systemPrompt },
        { role: 'user', content: userPrompt }
      ],
      max_tokens: 4096,
      temperature: 0.6,
      top_p: 1,
      top_k: 40,
      frequency_penalty: 0,
      presence_penalty: 0,
      stop: null,
      prompt_truncate_len: 1500,
    }),
  });

  if (!response.ok) {
    throw new Error(`API error: ${response.status}`);
  }
  const data = await response.json();
  return data.choices[0]?.message?.content;
}
```

---

## 5. Parameter Reference

| Parameter                      | Description                                                                 |
|-------------------------------|-----------------------------------------------------------------------------|
| `model`                        | Model identifier (here: Dobby Mini Llama)                                  |
| `messages`                     | Chat history array using roles                                             |
| `max_tokens`                   | Max tokens for the response (supports up to model’s context window)         |
| `temperature`                  | Sampling randomness (lower → more deterministic)                            |
| `top_p`                        | Nucleus sampling threshold                                                  |
| `top_k`                        | Sample from top-K most probable tokens                                      |
| `frequency_penalty`            | Penalize repeated phrases                                                   |
| `presence_penalty`             | Penalize topic reuse                                                        |
| `stop`                         | Sequence to halt generation                                                 |
| `prompt_truncate_len`          | Truncate input if too long                                                 |
| `stream` (boolean)             | If `true`, tokens will be sent incrementally                                |

---

## 6. Best Practices in React

When integrating Fireworks AI into a React application:

1. **Store API Key securely**  
   Use `VITE_FIREWORKS_API_KEY` or another env var. Never commit keys to GitHub.

2. **Manage Chat History**  
   Store messages in state and optionally in `localStorage` to persist across reloads.

3. **Show Loading States**  
   Provide UX feedback when awaiting API responses.

4. **Error Handling**  
   Gracefully handle network errors or invalid API responses.

5. **Control Costs**  
   - Use `max_tokens` conservatively.  
   - Limit message history passed to the model.  
   - Use `prompt_truncate_len` to avoid excessive token usage.

---

### Example: React Chat Component

```tsx
import { useState } from 'react';

export default function Chat() {
  const [input, setInput] = useState('');
  const [messages, setMessages] = useState<{role: 'user' | 'assistant'; content: string}[]>([]);
  const [loading, setLoading] = useState(false);

  async function sendMessage() {
    if (!input.trim()) return;
    const apiKey = import.meta.env.VITE_FIREWORKS_API_KEY;

    setMessages([...messages, { role: 'user', content: input }]);
    setInput('');
    setLoading(true);

    const res = await fetch('https://api.fireworks.ai/inference/v1/chat/completions', {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${apiKey}`,
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        model: 'accounts/sentientfoundation-serverless/models/dobby-mini-unhinged-plus-llama-3-1-8b',
        messages: [...messages, { role: 'user', content: input }],
        max_tokens: 512,
        temperature: 0.6
      }),
    });

    const data = await res.json();
    const reply = data.choices[0]?.message?.content ?? '';
    setMessages(m => [...m, { role: 'assistant', content: reply }]);
    setLoading(false);
  }

  return (
    <div>
      <div>
        {messages.map((m, i) => <p key={i}><b>{m.role}:</b> {m.content}</p>)}
        {loading && <p>Loading...</p>}
      </div>
      <input value={input} onChange={e => setInput(e.target.value)} onKeyDown={e => e.key === 'Enter' && sendMessage()} />
      <button onClick={sendMessage}>Send</button>
    </div>
  );
}
```

---

## 7. Streaming Responses

For a smoother UX, you can stream tokens as they are generated.

### Streaming Example (React)

```tsx
async function sendMessageStreaming(input: string, onToken: (chunk: string) => void) {
  const apiKey = import.meta.env.VITE_FIREWORKS_API_KEY;

  const res = await fetch('https://api.fireworks.ai/inference/v1/chat/completions', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${apiKey}`,
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      model: 'accounts/sentientfoundation-serverless/models/dobby-mini-unhinged-plus-llama-3-1-8b',
      messages: [{ role: 'user', content: input }],
      stream: true,
    }),
  });

  if (!res.body) throw new Error('No response body');
  const reader = res.body.getReader();
  const decoder = new TextDecoder('utf-8');
  let buffer = '';

  while (true) {
    const { done, value } = await reader.read();
    if (done) break;
    buffer += decoder.decode(value, { stream: true });
    const parts = buffer.split('\n\n');
    for (let i = 0; i < parts.length - 1; i++) {
      if (parts[i].startsWith('data:')) {
        const data = JSON.parse(parts[i].slice(5));
        const token = data.choices?.[0]?.delta?.content;
        if (token) onToken(token);
      }
    }
    buffer = parts[parts.length - 1];
  }
}
```

---

## 8. Advanced Usage

- **Function Calling**: Define tools/functions, and let the model generate function arguments.  
- **JSON Mode**: Ensure structured output by asking for strict JSON.  
- **Hybrid Prompts**: Combine system and user prompts for better control.  

---

## 9. Summary

1. **Configure** with `FIREWORKS_API_KEY`.  
2. **Integrate** using fetch/React or SDKs.  
3. **Stream** tokens for smooth UX.  
4. **Optimize** prompts and tokens for cost efficiency.  
5. **Apply best practices** for error handling, UX, and secure key storage.  
