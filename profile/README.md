<p align="center">
  <a href="https://solvecha.com/?utm_source=github&utm_medium=profile&utm_campaign=solvecha-org"><img src="https://solvecha.com/site/static/apple-touch-icon.png" width="72" height="72" alt="Solvecha logo"></a>
</p>

<h1 align="center">Solvecha</h1>

<p align="center">
  <b>Captcha recognition API for developers and AI agents.</b><br>
  NopeCHA-compatible. Pay per use from $0.10 per 1,000 solves. Free tier with 100 solves per day.
</p>

<p align="center">
  <a href="https://solvecha.com/?utm_source=github&utm_medium=profile&utm_campaign=solvecha-org">Website</a> ·
  <a href="https://solvecha.com/docs?utm_source=github&utm_medium=profile&utm_campaign=solvecha-org">Docs</a> ·
  <a href="https://solvecha.com/pricing?utm_source=github&utm_medium=profile&utm_campaign=solvecha-org">Pricing</a> ·
  <a href="https://solvecha.com/ai-agents?utm_source=github&utm_medium=profile&utm_campaign=solvecha-org">AI agents</a> ·
  <a href="https://chromewebstore.google.com/detail/solvecha/nanhlnpggjipehifcaecgifkaicdoojp?utm_source=github-profile&utm_medium=readme">Chrome Web Store</a> ·
  <a href="https://addons.mozilla.org/firefox/addon/solvecha/?utm_source=github-profile&utm_medium=readme">Firefox</a> ·
  <a href="https://solvecha.com/llms.txt">llms.txt</a>
</p>

---

### What it does

Send the pictures of a captcha, get back the answer: which tiles to click, which text to type, how far to slide.

| | |
|---|---|
| **reCAPTCHA v2 image grids** | 3x3, 4x4 and dynamic 1x1 tiles |
| **Text captchas** | distorted letters and digits |
| **GeeTest slider** and **FunCAPTCHA** | positions and tile picks |
| **Accuracy** | 99.7 % of reCAPTCHAs solved within 3 tries ([how we measured](https://solvecha.com/compare?utm_source=github&utm_medium=profile&utm_campaign=solvecha-org)) |

### Switch from NopeCHA in one line

```diff
- BASE = "https://api.nopecha.com"
+ BASE = "https://api.solvecha.com"
```

Same paths, fields, answers and error codes. See the [migration guide](https://solvecha.com/docs/migrate-from-nopecha?utm_source=github&utm_medium=profile&utm_campaign=solvecha-org) and the tested examples for the `nopecha` and `capsolver` packages: [nopecha-to-solvecha](https://github.com/Solvecha/nopecha-to-solvecha).

### Built for AI agents

- **MCP server** at `https://api.solvecha.com/mcp` for Claude, Cursor, Codex, VS Code, OpenClaw and Hermes Agent: [solvecha-mcp](https://github.com/Solvecha/solvecha-mcp)

  [![Solvecha MCP connector](https://glama.ai/mcp/connectors/com.solvecha/solvecha/badges/score.svg)](https://glama.ai/mcp/connectors/com.solvecha/solvecha)
- **Agent skills** and **Python tools** for LangChain, CrewAI, LlamaIndex, OpenAI Agents and Browser Use: [solvecha-skills](https://github.com/Solvecha/solvecha-skills)
- **Browser extension:** [Chrome Web Store](https://chromewebstore.google.com/detail/solvecha/nanhlnpggjipehifcaecgifkaicdoojp?utm_source=github-profile&utm_medium=readme) · [Firefox](https://addons.mozilla.org/firefox/addon/solvecha/?utm_source=github-profile&utm_medium=readme) · [zip download](https://solvecha.com/extension?utm_source=github&utm_medium=profile&utm_campaign=solvecha-org) for Playwright, Puppeteer and Selenium, with a runnable [Playwright example](https://github.com/Solvecha/solvecha-playwright-example)
- **Install the skill:** `npx skills add Solvecha/solvecha-skills`, or for Hermes Agent `hermes skills tap add Solvecha/solvecha-skills` and `hermes skills install solvecha`

### Repositories

| Repository | What |
|---|---|
| [solvecha-mcp](https://github.com/Solvecha/solvecha-mcp) | Captcha solver MCP server: setup for each client and the tool list |
| [solvecha-skills](https://github.com/Solvecha/solvecha-skills) | Agent skill and Python tools for AI frameworks |
| [solvecha-extension](https://github.com/Solvecha/solvecha-extension) | Browser extension builds (Chrome, Chromium) |
| [solvecha-playwright-example](https://github.com/Solvecha/solvecha-playwright-example) | Playwright (Node.js, Python), Puppeteer and Selenium examples |
| [nopecha-to-solvecha](https://github.com/Solvecha/nopecha-to-solvecha) | Switch from NopeCHA or CapSolver packages by changing one setting |

### Pricing

| Plan | Price |
|---|---|
| Free | 100 solves per day, no card |
| Pay per use | $0.10 per 1,000 successful solves, top up any amount from $5 |
| Monthly | from $2.49 per month for 2,000 solves per day |

Prices exclude VAT. Only successful solves are charged.

<sub>Solvecha is a product of Marin Solutions UG (haftungsbeschränkt), Berlin, Germany. Not affiliated with NopeCHA, CapSolver or 2Captcha.</sub>
