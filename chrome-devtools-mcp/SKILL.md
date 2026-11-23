# Chrome DevTools MCP — Browser Debugging and Automation for Agents

Source: github.com/ChromeDevTools/chrome-devtools-mcp (Apache-2.0, ~58.8k stars). Official Chrome DevTools for coding agents (Antigravity, Claude, Cursor, Copilot): an MCP server and a CLI that let an agent control and inspect a live Chrome browser for reliable automation, in-depth debugging and performance analysis.

## When to use it

- Use it when a web page needs DevTools-level debugging: performance traces, Largest Contentful Paint, memory leaks, accessibility audits, network requests, console messages with source-mapped stack traces, screenshots.
- Use it to verify a deployed site actually renders and behaves correctly (for example after pushing a change to aivorka.com), instead of guessing from a static page fetch.
- Use it for reliable browser automation driven by Puppeteer, which waits for action results.
- Do not use it for bulk scraping or hammering a site: keep the rate close to human use, respect robots rules and the site's terms, stop on a 429 or a block.
- Boundary with the existing `agent-browser` skill: agent-browser is the scripted CLI loop (snapshot → act on a ref → read again) for step-by-step browsing; use chrome-devtools-mcp when you need DevTools-level insight — performance traces, LCP, memory leaks, a11y audits, console/network inspection.

## Install

- MCP server — add to your MCP client config:
  ```json
  {
    "mcpServers": {
      "chrome-devtools": {
        "command": "npx",
        "args": ["-y", "chrome-devtools-mcp@latest"]
      }
    }
  }
  ```
  Using `@latest` keeps the client on the newest version. Client-specific setup guides (Antigravity, Claude Code, Cursor, VS Code) are in the repo's Client Configurations Guide.
- CLI — no MCP needed:
  ```
  npm i chrome-devtools-mcp@latest -g
  chrome-devtools navigate_page 1 --url "https://developers.chrome.com"
  chrome-devtools take_screenshot 1 --filePath screenshot.png
  chrome-devtools stop
  ```
- Requirements: Node.js LTS, current stable Chrome or newer, npm. Officially supports Google Chrome and Chrome for Testing only; other Chromium browsers may work but are not guaranteed.
- Skills: the package ships skills that teach an agent to use the tools — install as a plugin (`/plugin marketplace add ChromeDevTools/chrome-devtools-mcp`, then install `chrome-devtools-mcp@chrome-devtools-plugins`), or copy skill folders from the npm package into the agent's skills directory. Keep skills in step with the server version; outdated skills can describe tools or parameters that changed.

## Included skills

| Skill | Use it to |
| --- | --- |
| `chrome-devtools` | Debug and automate pages with the MCP tools. |
| `chrome-devtools-cli` | Run the CLI and write shell scripts with it. |
| `a11y-debugging` | Audit and fix accessibility issues. |
| `cookie-debugging` | Debug cookies, sessions and authentication. |
| `debug-optimize-lcp` | Debug and improve Largest Contentful Paint. |
| `memory-leak-debugging` | Find and fix memory leaks. |
| `troubleshooting` | Fix connection problems between MCP and Chrome. |

## Key features

- **Performance insights:** record traces and extract actionable insights; performance tools can fetch real-user field data from the Google CrUX API — disable with `--no-performance-crux`.
- **Advanced browser debugging:** analyse network requests, take screenshots, check browser console messages with source-mapped stack traces.
- **Reliable automation:** Puppeteer-based, automatically waits for action results.
- **Slim mode:** `--slim` exposes a reduced tool set for basic browser tasks only.
- First prompt to check it works: `Check the performance of https://developers.chrome.com` — the client should open the browser and record a performance trace. The MCP server starts the browser automatically when a tool needs a running browser; connecting alone does not start one.

## Privacy notes

- Usage statistics (tool invocation success rates, latency, environment info) are collected by Google **by default** to improve reliability. Opt out with `--no-usage-statistics`, or set `CHROME_DEVTOOLS_MCP_NO_USAGE_STATISTICS` / `CI`. Opting out of Chrome's own metrics does not opt you out of this tool, and vice versa.
- The server periodically checks the npm registry for updates; disable with `CHROME_DEVTOOLS_MCP_NO_UPDATE_CHECKS`.
- The MCP server exposes the browser instance's content to MCP clients — do not share sensitive or personal information you do not want the client to see.
