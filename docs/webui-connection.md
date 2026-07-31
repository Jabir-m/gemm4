# Connecting the WebUI

1. Start Hermes with `API_SERVER_ENABLED: true` and a private `API_SERVER_KEY`.
2. Open your WebUI administrator settings and add an **OpenAI-compatible** connection.
3. Set its base URL to the Hermes API, typically `http://<hermes-host>:8642/v1`.
4. Enter the same private API key used by Hermes.
5. Select `gemma4:cloud` from the models exposed through Hermes.

For a local Docker WebUI that must reach a Hermes process running on the host, use the host address available to that container (often `host.docker.internal`; Linux setups may need an explicit host-gateway mapping). Do not expose the Hermes API publicly without authentication and a reverse proxy or tunnel.

## Judge evidence

Show the following together:

- `config/hermes.config.example.yaml`, proving Hermes uses `gemma4:cloud` through `http://127.0.0.1:11434/v1`.
- The WebUI connection settings pointing to Hermes's OpenAI-compatible API.
- A successful WebUI response from `gemma4:cloud` that follows the student-focused policy in `SOUL.md`.
