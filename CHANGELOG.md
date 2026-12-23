# Changelog

All notable changes to this project are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- Gemini CLI extension manifest (`gemini-extension.json`) and context file (`GEMINI.md`), so the repository can be installed with `gemini extensions install` and listed in the Gemini CLI extensions gallery.
- Claude Code plugin manifest (`.claude-plugin/plugin.json`) with the remote server and a 512×512 icon (`assets/icon.png`).
- README: Glama badge, Add to Kiro install link, and support and privacy links.

### Changed

- `server.json` now matches version 1.0.1 published on the official MCP Registry: new description, `websiteUrl` `https://cryptoquant.com/mcp`, `registryBaseUrl` for the npm package, and `CRYPTOQUANT_API_KEY` as the only listed environment variable. The proxy itself is unchanged and still reads `CRYPTOQUANT_MCP_URL`.

### Fixed

- The API key link now points to `https://cryptoquant.com/settings/api`. The old `https://cryptoquant.com/account/api` returns 404. Affects the setup message printed without a key, the README, CONTRIBUTING and the `CRYPTOQUANT_API_KEY` description in `server.json`.

## [1.0.0] - 2026-10-02

### Changed (breaking)

- The npm package is now a stdio proxy to the remote CryptoQuant MCP server (`https://mcp.cryptoquant.com/mcp`). Tools are served by the remote server, so local and remote installs expose the same tools.
- An API key is required. Set `CRYPTOQUANT_API_KEY`; a key saved by 0.x in `~/.cryptoquant/credentials` is still read. Without a key the proxy prints setup instructions and exits.
- Removed the `initialize` and `reset_session` tools.
- Removed the JavaScript library exports.

### Added

- QuickTake and Research tools (`recent_research`, `recent_quicktake`, `query_research`, `query_quicktake`) through the remote server.
- Agent Plugins manifest (`plugin.json`), `mcp.json` for the remote server, and the `cryptoquant-onchain` skill.
- `mcpName` in package.json so the npm package can be listed on the official MCP Registry entry `com.cryptoquant/mcp-server`.
- `CRYPTOQUANT_MCP_URL` to point the proxy at another server (https, or http on a loopback address).

## [0.2.0]

- Local stdio MCP server with endpoint discovery, data queries, and metric descriptions.
