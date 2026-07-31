# Hermes Student Success Assistant

An omnichannel, low-bandwidth academic-support agent for FUTMinna students. The project combines **Hermes**, **Gemma 4 Cloud through Ollama**, and a browser-based **WebUI** so students can receive tutoring, revision plans, flashcards, STEM simulations, and academic documents from familiar channels.

## Gemma 4 integration

The live Hermes configuration uses Ollama's OpenAI-compatible endpoint and selects `gemma4:cloud` as its default model:

```yaml
model:
  provider: ollama-launch
  base_url: http://127.0.0.1:11434/v1
  default: gemma4:cloud
providers:
  ollama-launch:
    api: http://127.0.0.1:11434/v1
    default_model: gemma4:cloud
    models:
      - gemma4:cloud
```

This exact non-secret configuration is in [config/hermes.config.example.yaml](config/hermes.config.example.yaml). The production identity and student-safety prompt is in [SOUL.md](SOUL.md).

## Architecture

```text
Students (WebUI / WhatsApp / Telegram)
                |
                v
       Hermes Agent + SOUL.md
                |
                v
  Ollama OpenAI-compatible API (127.0.0.1:11434/v1)
                |
                v
          gemma4:cloud
```

The WebUI is a client surface. Configure it to call Hermes's OpenAI-compatible API; Hermes then routes model inference to Ollama and `gemma4:cloud`. See [docs/webui-connection.md](docs/webui-connection.md).

## Run for a judge demo

1. Install and start Ollama, then authenticate/configure access to the cloud model supplied by your Ollama installation.
2. Install Hermes and copy the example configuration:

   ```bash
   cp config/hermes.config.example.yaml ~/.hermes/config.yaml
   cp SOUL.md ~/.hermes/SOUL.md
   ```

3. Start Hermes with its API server enabled. Set a new private API key locally; never commit it.
4. In WebUI, add an OpenAI-compatible connection pointing to the Hermes API endpoint, normally `http://HOST:8642/v1`, with the API key from your local configuration.
5. Demonstrate a student request, such as: “Create a five-day CSC 201 revision plan for a student with two hours each evening.”

## Repository safety

No live `.env`, API key, WebUI database, chat history, sessions, or logs are included. Copy `.env.example` to `.env` and fill in local values. The supplied `docker-compose.hermes-reference.yml` is an upstream Hermes deployment reference; it is not a snapshot of the live instance.

## Team

Developed by the **Builder Team: Jabir, Muhammad, Daniel, and Ahmad**.
