# Clerk Marketplace

Plugin marketplace for [Clerk](https://github.com/mekenthompson/clerk), the multi-agent Claude Code orchestrator.

## Plugins

| Plugin | Description |
|--------|-------------|
| `clerk-telegram` | Telegram channel plugin with daemon-based topic routing |

## Usage

Add this marketplace to Claude Code:

```
/plugin marketplace add mekenthompson/clerk-marketplace
```

Then install a plugin:

```
/plugin install clerk-telegram@clerk-marketplace
```
