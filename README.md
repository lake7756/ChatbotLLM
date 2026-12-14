# ChatbotLLM

A command-line chatbot in Node.js that talks to an LLM through GitHub Copilot's chat API. It keeps the conversation history, so follow-up 
questions work in context.

## Features

- Interactive chat in the terminal, with conversation history kept between turns
- Optional first message passed as a command-line argument
- Reusable `CopilotLLM` class with a configurable model (default `gpt-4.1`), timeout, token limit and temperature
- Support for passing `tools` to the API
- Request timeouts using `AbortController`
- Type `exit` or `quit` to stop

## Project structure

| File | Purpose |
|------|---------|
| `copilot_llm.js` | `CopilotLLM` class and the helper that gets a Copilot token from a GitHub token |
| `call_llm_minimal.js` | Interactive chat loop built on `readline` |

## Requirements

- Node.js 18 or later (uses the built-in `fetch`)
- A GitHub account with Copilot access
- A GitHub token set as `GITHUB_TOKEN`

## Setup and usage

```bash
git clone https://github.com/lake7756/ChatbotLLM.git
cd ChatbotLLM

# macOS / Linux
export GITHUB_TOKEN=your_token_here

# Windows (PowerShell)
$env:GITHUB_TOKEN="your_token_here"

node call_llm_minimal.js
```

To start with a message:

```bash
node call_llm_minimal.js "Explain closures in JavaScript"
```

## Using the class in your own code

```javascript
const { CopilotLLM, getCopilotTokenViaInternalEndpoint } = require('./copilot_llm.js');

const token = await getCopilotTokenViaInternalEndpoint(process.env.GITHUB_TOKEN);
const llm = new CopilotLLM(token, 'gpt-4.1');

const reply = await llm.invoke([{ role: 'user', content: 'Hello!' }]);
console.log(reply);
```

## Notes

- Never commit your token. Keep it in an environment variable.

## Tech

JavaScript (Node.js), `fetch`, `readline`
