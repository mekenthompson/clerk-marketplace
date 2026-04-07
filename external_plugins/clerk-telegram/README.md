# Clerk Telegram Channel

MCP channel plugin for Clerk that connects to the clerk-telegram-daemon
for multi-agent topic routing.

## Setup

This plugin is used automatically by Clerk. See [mekenthompson/clerk](https://github.com/mekenthompson/clerk) for setup instructions.

## How it works

Instead of polling Telegram directly (which causes 409 conflicts with multiple agents), this plugin connects to a shared daemon via Unix socket. The daemon handles all Telegram communication and routes messages by topic ID.
