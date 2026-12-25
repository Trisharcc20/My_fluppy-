# MyFluppy · Browser prototype

This version of MyFluppy puts the conversation layout, styling and JavaScript in [one HTML file](My_fluppy-.html). It explores suggestion chips, a typing indicator and a running message history.

## Preview

Open `My_fluppy-.html` locally to inspect the interface. No build step is required. The chat request itself needs network access and a supported Gemini model.

## How a conversation works

1. A typed prompt or suggestion adds a user turn to the in-memory history.
2. The browser sends the conversation to Gemini and shows a typing indicator.
3. A successful response adds a model turn. If the call fails, the script removes the pending user turn so it will not be sent twice.

The page saves an entered API key in browser local storage and calls the provider directly. Avoid entering a production key or hosting this version with credentials. Clearing a conversation and clearing the site's stored credentials are separate actions.

See the [Flask version](https://github.com/Trisharcc20/myfluppy) for a different request flow with a Python backend.

[MIT license](LICENSE)
