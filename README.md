# ads

Workspace for installing and using the [Claude Ads](https://github.com/AgriciDaniel/claude-ads) skill in Claude Code.

Claude Ads is a paid-advertising audit and optimization skill: 250+ checks across Google, Meta, YouTube, LinkedIn, TikTok, Microsoft, and Apple Ads, with scoring, parallel subagents, industry templates, and AI creative generation.

## Install

Pick one.

### Plugin marketplace (recommended)

In Claude Code:

```
/plugin marketplace add AgriciDaniel/claude-ads
/plugin install claude-ads@agricidaniel-claude-ads
```

### One-shot script

Unix / macOS / Linux:

```sh
curl -fsSL https://raw.githubusercontent.com/AgriciDaniel/claude-ads/main/install.sh | bash
```

Windows PowerShell:

```powershell
irm https://raw.githubusercontent.com/AgriciDaniel/claude-ads/main/install.ps1 | iex
```

### Manual

```sh
git clone https://github.com/AgriciDaniel/claude-ads.git
cd claude-ads
./install.sh        # Unix/macOS/Linux
.\install.ps1       # Windows PowerShell
```

The script writes skill files to `~/.claude/skills/` and agents to `~/.claude/agents/`, and pip-installs Python deps from `requirements.txt`.

## What gets installed

- 1 main skill (`ads` orchestrator)
- 19 sub-skills (per-platform + functional + creative)
- 10 agents (6 audit + 4 creative)
- 25 reference files
- 12 industry templates

## Usage

```
/ads audit            # full multi-platform audit
/ads plan saas        # strategic plan with industry template
/ads google           # Google Ads deep-dive
/ads meta             # Meta Ads deep-dive
/ads dna              # extract brand DNA from a URL
/ads create           # generate campaign brief
/ads generate         # generate ad creatives (requires banana-claude)
```

## Image generation (banana-claude)

`/ads generate` and `/ads photoshoot` need [banana-claude](https://github.com/AgriciDaniel/banana-claude), which uses Google Gemini (Nano Banana) for image gen.

The upstream `install.sh` must be run from a clone — it copies from its own script directory, so a piped `curl | bash` will fail.

```sh
git clone --depth 1 https://github.com/AgriciDaniel/banana-claude.git
cd banana-claude
./install.sh                       # skill only — configure MCP later
# or
./install.sh --with-mcp YOUR_KEY   # skill + MCP in one step
```

Get a free API key at <https://aistudio.google.com/apikey>. Then in Claude Code:

```
/banana setup        # if you didn't pass --with-mcp
/banana generate "a cat astronaut in space"
```

## Uninstall

```sh
curl -fsSL https://github.com/AgriciDaniel/claude-ads/raw/main/uninstall.sh | bash
```
