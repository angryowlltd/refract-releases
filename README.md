# Refract

Hot-swap your AI provider mid-session. Refract is a local LLM proxy that routes requests from Claude Code, Codex, and other ACP tools through OpenRouter, Anthropic, OpenAI, Ollama — or any OpenAI-compatible endpoint. Switch models without restarting your session.

## Features

- Route any ACP tool through any provider
- Hot-swap models and providers mid-conversation
- Configurable routing rules per request pattern
- Web search augmentation (DuckDuckGo built in)
- Dashboard for real-time request monitoring
- Runs locally — your data never touches our servers

## Install

Download the latest binary for your platform from the [releases page](https://github.com/angryowlltd/refract-releases/releases).

### macOS (Apple Silicon)

```bash
curl -L -o refract https://github.com/angryowlltd/refract-releases/releases/latest/download/refract-darwin-arm64
chmod +x refract
sudo mv refract /usr/local/bin/
```

### macOS (Intel)

```bash
curl -L -o refract https://github.com/angryowlltd/refract-releases/releases/latest/download/refract-darwin-amd64
chmod +x refract
sudo mv refract /usr/local/bin/
```

### Linux (amd64)

```bash
curl -L -o refract https://github.com/angryowlltd/refract-releases/releases/latest/download/refract-linux-amd64
chmod +x refract
sudo mv refract /usr/local/bin/
```

### Linux (arm64)

```bash
curl -L -o refract https://github.com/angryowlltd/refract-releases/releases/latest/download/refract-linux-arm64
chmod +x refract
sudo mv refract /usr/local/bin/
```

### Windows

Download `refract-windows-amd64.exe` or `refract-windows-arm64.exe` from the [latest release](https://github.com/angryowlltd/refract-releases/releases).

## Get Started

```bash
# 1. Activate your license (key from your Gumroad purchase)
refract license activate XXXX-XXXX-XXXX-XXXX

# 2. Create a config file
mkdir -p ~/.refract
cat > ~/.refract/config.json << 'EOF'
{
  "providers": [
    {
      "name": "openrouter",
      "type": "openai",
      "api_base_url": "https://openrouter.ai/api/v1/chat/completions",
      "api_key": "$OPENROUTER_API_KEY"
    }
  ],
  "routes": [
    {
      "name": "default",
      "provider": "openrouter",
      "model": "google/gemini-2.5-pro"
    }
  ]
}
EOF

# 3. Start the proxy
refract serve
```

## Verify a Download

Every release includes a `checksums.txt` file. Verify your binary:

```bash
sha256sum -c checksums.txt --ignore-missing
```

## Documentation

- [refract.run](https://refract.run) — product page

## License

This software is proprietary. A license key is required to use Refract. Purchase at [angryowl.gumroad.com/l/refract](https://angryowl.gumroad.com/l/refract).

One license key covers all v1.x updates.

## Support

Email [support@refract.run](mailto:support@refract.run) for help, refunds, or questions.

---

&copy; Angry Owl Ltd. All rights reserved.