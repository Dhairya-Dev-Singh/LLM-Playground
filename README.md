# LLM Playground

A single-file web app for learning how prompts and language models work. It streams chat completions directly from the Groq API.

## Features

- Loads available models from Groq when you enter an API key
- Streams responses and lets you stop a generation
- Analyses prompts for examples, roles, constraints and requested formats
- Shows response timing and token usage when Groq provides them
- Includes model-aware reasoning and web search controls
- Generates copyable cURL and Python request examples
- Uses plain HTML, CSS and JavaScript with no dependencies or build step

## Run the app

Open `index.html` in a modern browser. Enter your Groq API key to load models and send a prompt.

The app sends API requests directly from your browser to Groq. The key is entered at runtime. If you enable **Remember key in this tab**, the key is stored in session storage for that browser tab. Use **Clear key** to remove it.

## API endpoints

- Models: `GET https://api.groq.com/openai/v1/models`
- Chat completions: `POST https://api.groq.com/openai/v1/chat/completions`

See the [Groq API documentation](https://console.groq.com/docs/api-reference) for current parameters and model availability.

## Deploy

This is a static site. You can deploy it to Vercel or another static hosting service without installing packages or running a build.

## Security

Never commit your API key. Enter it only in the app at runtime, and clear it when finished, especially on a shared computer.

## License

No license has been specified.
