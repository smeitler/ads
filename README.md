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

Image generation (`/ads generate`, `/ads photoshoot`) additionally requires [banana-claude](https://github.com/AgriciDaniel/banana-claude):

```sh
curl -fsSL https://raw.githubusercontent.com/AgriciDaniel/banana-claude/main/install.sh | bash
# then in Claude Code:
/banana setup
```

## Uninstall

```sh
curl -fsSL https://github.com/AgriciDaniel/claude-ads/raw/main/uninstall.sh | bash
```
