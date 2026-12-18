# OpenCode LiteLLM budget

An OpenCode V2 plugin showing a LiteLLM **key** budget in the terminal footer (for example, `Bgt: 20%`). Stale and unavailable values are labelled. `/budget` refreshes and opens details. A Desktop session-header indicator is included but experimental and has not been verified in a real Desktop app. Browser-only web clients do not load the Desktop entry.

The key's spend can include other sessions and applications, may lag, and is not necessarily denominated in any particular currency. This is not a spending limit and the plugin cannot enforce one.

## Installation

Requires OpenCode V2. The original local implementation was tested for loading on 2.2.7. The TUI is distributed as precompiled Solid/OpenTUI JavaScript to avoid runtime JSX compilation differences. Desktop compatibility still needs verification. Add the following to `plugins` in your global `opencode.json(c)`, preserving existing entries:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": [{
    "package": "@semidark/opencode-litellm-budget",
    "options": {
      "providerID": "my-litellm",
      "keyInfoURL": "https://gateway.example/key/info",
    },
  }],
}
```

Replace both values with the configured OpenCode provider ID and your LiteLLM gateway's HTTPS key-info URL. The provider's `baseURL` and the URL above must have the same HTTPS origin (including port), and the key-info path must end in `/key/info`. This deliberately requires explicit endpoint selection; subpath deployments can use e.g. `https://gateway.example/proxy/key/info`. Requests do not follow redirects. The server uses the selected provider's configured `apiKey`, supporting literal and `{file:...}` values; unresolved or other credential forms make the budget unavailable. Never put credentials in the URL.

Configuring globally is required for Desktop. Use `/reload` if needed. Only configure an endpoint you trust with the provider's key; protect the OpenCode server because callers of this plugin's RPC can view sanitized budget data. The response body, key, and provider error details are not sent to clients or logged. The plugin reads no unrelated fallback key.

Values refresh approximately once a minute while a client is open. Requests are deduplicated, failures back off, and older successful data is marked stale. Gateway support for the authenticated `/key/info` endpoint and its permissions varies by LiteLLM deployment.

## Development

Run `bun install` and `bun run test`. Typecheck with `bun run typecheck`. Build the TUI with `bun run build:tui` and commit `dist/tui.js` when its source changes. The build script deliberately avoids npm Git-preparation lifecycle names. Tests import the packed TUI outside the checkout. The Desktop entry is a standalone CommonJS file using host-provided modules; its RPC contract is duplicated and must stay in sync with `rpc.ts`. The Desktop entry targets the legacy Electron Desktop host; migration to the new `gui/plugin.toml` contract is tracked in a GitHub issue. See [OpenCode plugin documentation](https://opencode.ai/docs/build/plugins).

To publish, bump `version` in `package.json`, commit, then push a tag: `git tag v<version> && git push --tags`. The `publish` workflow runs the checks and publishes to npm through OIDC trusted publishing with provenance.

MIT licensed; see [LICENSE](LICENSE).
