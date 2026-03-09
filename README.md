# CData Claude Skills

A collection of Claude Code skills for connecting to live data sources using [CData](https://www.cdata.com) drivers and the CData MCP Server.

## What These Skills Do

Each skill guides users through the full journey of working with a data source via CData:

- **Mode 1** — MCP already connected: identify your use case, map to the right CData technology, generate production-ready driver code
- **Mode 2** — Not yet set up: evaluate whether CData fits your use case, then walk through install, authentication, and MCP registration in Claude Code

## Available Skills

| Skill | Invoke | Data Source |
|---|---|---|
| [cdata-salesforce](./cdata-salesforce/) | `/cdata-salesforce` | Salesforce |
| [cdata-asana](./cdata-asana/) | `/cdata-asana` | Asana |

## Installation

Copy the skill folder(s) you need into your Claude Code skills directory:

**User-level** (available in all projects):
```bash
cp -r cdata-salesforce ~/.claude/skills/
cp -r cdata-asana ~/.claude/skills/
```

**Project-level** (current project only):
```bash
cp -r cdata-salesforce .claude/skills/
cp -r cdata-asana .claude/skills/
```

Then invoke in any Claude Code session with `/cdata-salesforce` or `/cdata-asana`.

## Requirements

- [Claude Code](https://claude.ai/code)
- [CData MCP Server](https://www.cdata.com/mcp/) for your data source (the skill guides you through setup if not yet installed)

## More Data Sources

Additional skills for other CData-supported sources (NetSuite, HubSpot, MySQL, etc.) will be added to this repository over time.
