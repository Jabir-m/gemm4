# Hermes Student Success Assistant

An omnichannel, low-bandwidth academic-support agent for FUTMinna students. The project combines **Hermes**, **Gemma 4 Cloud through Ollama**, and a browser-based **WebUI** so students can receive tutoring, revision plans, flashcards, STEM simulations, and academic documents from familiar channels.

## What's in this repository

- `hermes/` — the complete live Hermes source tree used by this deployment, excluding generated virtual environments, `node_modules`, Git metadata, and private runtime files.
- `SOUL.md` — the student-support identity, safety rules, and social-impact workflow used by the live agent.
- `config/` — a safe, non-secret Hermes configuration that proves the Gemma 4/Ollama integration.
- `webui/` — a sanitized Open WebUI system-service template and connection guide.

The WebUI application itself is Open WebUI. Its source is maintained upstream; this project supplies the configuration required to connect it to the Hermes + Gemma 4 deployment.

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

## Install from this repository

### Linux server or laptop

```bash
git clone https://github.com/Jabir-m/gemm4.git
cd gemm4/hermes
./setup-hermes.sh
```

After setup, copy the project identity and safe configuration into the Hermes home directory, then replace the placeholder API key with a new private value:

```bash
cp ../SOUL.md ~/.hermes/SOUL.md
cp ../config/hermes.config.example.yaml ~/.hermes/config.yaml
```

Start the Hermes gateway and configure the WebUI according to [docs/webui-connection.md](docs/webui-connection.md). For a persistent Open WebUI server, adapt [webui/open-webui.service.example](webui/open-webui.service.example) and keep its API key private.

## Contributing

Fork this repository, create a focused branch, test your change, then open a pull request. Work on the Hermes runtime inside `hermes/`; changes to the student experience belong in `SOUL.md` or the project configuration.

Do not commit `.env` files, API keys, WebUI databases, student records, sessions, or logs. See [CONTRIBUTING.md](hermes/CONTRIBUTING.md) for upstream coding and contribution guidance.

## Repository safety

No live `.env`, API key, WebUI database, chat history, sessions, or logs are included. Copy `.env.example` to `.env` and fill in local values. The supplied `docker-compose.hermes-reference.yml` is an upstream Hermes deployment reference; it is not a snapshot of the live instance.

## Team

Developed by the **Builder Team: Jabir, Muhammad, Daniel, and Ahmad**.
