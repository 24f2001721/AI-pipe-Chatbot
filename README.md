# AI Pipe Chat

A single-page chatbot built with HTML, CSS and vanilla JavaScript. It sends messages to AI Pipe through the browser and lets you choose an OpenRouter model. All styles and scripts are included in `index.html`.

## Quick start

1. Download `index.html` and open it in a modern browser. You can also use **Live Server** in VS Code.
2. Sign in to [AI Pipe](https://aipipe.org/login) and get your API token.
3. Open **Settings** in the chatbot and paste the token into **API key**.
4. Choose a model or type an OpenRouter model ID, then click **Save settings**.
5. Type a message and press **Enter** to send it. Use **Shift + Enter** for a new line.

The default model is `openai/gpt-4.1-nano`. To try a free model, enter `openrouter/free` in the **Model** field. Availability depends on the account and provider limits.

## Chat controls

- Click a suggested prompt to edit it before sending.
- Click the model name below the message box to change models.
- Use **Stop response** to cancel a pending request.
- Select **Copy response** to copy an answer.
- Click **New chat** to clear the conversation and keep the current settings.

## How it works

The browser uses the Fetch API to send a POST request to `https://aipipe.org/openrouter/v1/chat/completions`. The request includes the selected model and the conversation so far, allowing the assistant to answer follow-up questions. Longer chats can consume more tokens.

The chatbot keeps your token and conversation in memory. Reloading or closing the page clears both from the app. AI Pipe receives the token for authentication and forwards chat requests through OpenRouter. Keep your token out of source code, screenshots and Git commits.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| Insufficient credits | Check your AI Pipe usage. Try `openrouter/free` with a short prompt in a new chat. Account restrictions can also block free models. |
| API key rejected | Paste a valid AI Pipe token without the `Bearer` prefix. |
| Rate limit reached | Wait before retrying and check your account limits. |
| No response | Check your internet connection and try the same prompt in the [AI Pipe Playground](https://aipipe.org/playground). |

## References

- [AI Pipe documentation](https://aipipe.org/)
- [OpenRouter free model router](https://openrouter.ai/openrouter/free)
- [OpenRouter credit and rate limits](https://openrouter.ai/docs/api-reference/limits)

## License

This project is licensed under the [MIT License](LICENSE).

Copyright © 2026 Divyanshu Yadav.