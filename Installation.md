# Installation & Setup

[Home](Home) · Installation · [Tools Reference](Tools-Reference) · [Architecture](Architecture) · [Providers](Providers) · [Configuration](Configuration) · [Reliability](Reliability) · [Security](Security) · [Testing](Testing) · [Troubleshooting](Troubleshooting) · [Project Tracker](Project-Tracker)

---

## Requirements

| Requirement | Version | Notes |
| --- | --- | --- |
| Swift | **6.3.3** | The manifest declares `swift-tools-version: 6.3`; older toolchains cannot parse it |
| macOS | 13 or newer | The MCP Swift SDK declares macOS 13 as its minimum |
| Xcode | 26.x | Provides the Swift 6.3 toolchain |
| Python 3 | any | Only for the optional end-to-end smoke test |

There is no runtime dependency on Node or Python. The build fetches two pinned
dependencies:

- [`modelcontextprotocol/swift-sdk`](https://github.com/modelcontextprotocol/swift-sdk)
  `0.12.1` — exact pin
- [`scinfu/SwiftSoup`](https://github.com/scinfu/SwiftSoup) `2.13.5` — exact pin

## Build

```bash
git clone https://github.com/Pummelchen/MCPSearch.git
cd MCPSearch
swift build -c release
```

The executable is at:

```bash
swift build -c release --show-bin-path    # directory containing SwiftWebSearchMCP
```

| Product | Kind | Purpose |
| --- | --- | --- |
| `SwiftWebSearchMCP` | executable | The MCP stdio server |
| `WebSearchCore` | library | Search, fetch and reliability logic, with no MCP coupling |

## Credentials

**All credentials are optional.** The server starts with none and reports exactly what
is missing, so there is no configuration step that can prevent it from booting.

| Situation | Provider path |
| --- | --- |
| Fastest useful start | `TAVILY_API_KEY` |
| Broad independent index | `BRAVE_SEARCH_API_KEY` |
| Index diversity | `MOJEEK_API_KEY` |
| Semantic retrieval | `EXA_API_KEY` |
| No vendor account at all | `SEARXNG_BASE_URL` (self-hosted) |

Secrets are read from the environment or a `KEY=VALUE` config file. They are never
written to disk and never logged. See **[Configuration](Configuration)**.

## Client configuration

MCP clients launch the server as a subprocess and speak JSON-RPC over stdio. The shape
is broadly the same everywhere:

```json
{
  "mcpServers": {
    "web-search": {
      "command": "/absolute/path/to/SwiftWebSearchMCP",
      "env": {
        "TAVILY_API_KEY": "tvly-...",
        "BRAVE_SEARCH_API_KEY": "..."
      }
    }
  }
}
```

Notes that apply to every client:

- Use an **absolute** path to the executable.
- Environment variables are the preferred credential source for stdio deployments.
- Leave stdout alone. Diagnostics go to stderr, and stdout carries protocol framing
  only; anything that intercepts or rewrites stdout will corrupt the session.

| Client | Where configuration goes |
| --- | --- |
| Claude Desktop | `claude_desktop_config.json` under `mcpServers` |
| Claude Code | `claude mcp add` or the project MCP config |
| Cursor / VS Code | the client's MCP server settings |
| Codex | its MCP server configuration |

## Verifying the install

Run the server directly and complete a handshake:

```bash
BIN="$(swift build -c release --show-bin-path)/SwiftWebSearchMCP"
python3 scripts/mcp_smoke.py "$BIN"
```

The smoke test performs a real `initialize`, lists the tools and verifies their schemas,
confirms that an unconfigured search fails cleanly, and asserts that every stdout line
is valid JSON.

To check the server by hand:

```bash
SEARXNG_BASE_URL=https://searx.example.com "$BIN"
```

Startup diagnostics appear on stderr, including which providers were configured.

## Keeping the toolchain current

A `swift-tools-version` mismatch fails loudly rather than mysteriously:

```
error: 'mcpsearch': package 'mcpsearch' is using Swift tools version 6.3.0
but the installed version is 5.10.0
```

That means the selected toolchain is too old. Select a newer Xcode:

```bash
sudo xcode-select -s /Applications/Xcode_26.6.app
swift --version
```

## Next steps

- **[Configuration](Configuration)** — every environment variable
- **[Tools Reference](Tools-Reference)** — what to call and what comes back
- **[Troubleshooting](Troubleshooting)** — if a search returns nothing
