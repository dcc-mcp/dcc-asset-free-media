# DCC-MCP Free Media Assets

<p align="center">
  <img src="docs/assets/dcc-asset-free-media.svg" alt="DCC-MCP · FREE-MEDIA-ASSETS" width="600">
</p>

## Agent workflow

AI agents can use `dccmcp` for discovery and calls; the default local
profile may call an instance directly, while gateway routing is available.
IDE users may use the MCP endpoint. Prefer typed skills and tools over raw scripts.

### Install or update the CLI

`dccmcp` is the preferred control path for shell-capable agents.
The `dcc-mcp-cli` executable remains a compatibility alias. If `dccmcp` is
missing, even when an older `dcc-mcp-cli` exists, ask the user before
installing the latest official release:

```bash
# Linux/macOS
curl -fsSL https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-core/main/scripts/install-cli.sh | sh

# Windows PowerShell
powershell -ExecutionPolicy Bypass -c "irm https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-core/main/scripts/install-cli.ps1 | iex"
```

Keep an official build current through the release manifest:

```bash
dccmcp update check
dccmcp update
```

`update` checks, downloads, and stages the latest CLI for the next eligible launch. Help, version, and
read-only inspection commands do not apply a staged update. It
does not update a running `dcc-mcp-server`; update that server in its own
environment.

```bash
dccmcp dcc-types
dccmcp list
dccmcp search --query "<task>" --dcc-type <host>
# Follow the returned next_step before calling the selected tool.
dccmcp call <tool-slug> --json '{"key":"value"}'
```

`dcc-types` reports release-catalog support; `list` reports live sessions. If a
search returns a `next_step`, follow it to load a skill, describe the tool, or call it as directed. For post-task improvement,
route task calls with `--require-gateway --agent-session-id <task-id>`, then
query `dccmcp stats --range 24h --session-id <task-id>`. Direct local MCP
calls are not included in gateway statistics. Pass the bounded evidence to
the `review_skill_improvement` prompt from `dcc-mcp-skills-creator`.


DCC-neutral skills for finding and downloading media used by content and game demos.
Review each item's source and license terms before use.

- `pexels-video-assets` searches the official Pexels API and downloads selected video files.
- `mixkit-free-assets` downloads selected Mixkit music, sound effects, and explicit AE template ZIPs.
- `github-release-plugins` inspects licensed open-source GitHub projects and downloads release assets and records their computed SHA-256 and repository license metadata.
- `game-icons-assets` searches and downloads CC BY 3.0 SVG icons from Game-Icons.net.
- `google-font-assets` searches Google Fonts and downloads one font variant with its family license; keyless mode provides the pinned Noto Sans SC Regular fallback.

Media and font downloads return a validated `AssetDescriptor` with a local file, source URL,
and available attribution and license information. GitHub plugin downloads instead return a
`plugin_package` containing the local path, source, repository license, size, and computed SHA-256.
That digest is not compared with an independently trusted checksum, and the repository license
does not establish the license of each release binary. The skills do not import into Adobe apps;
pass an appropriate result to an adapter skill for that step.

Pexels requires `PEXELS_API_KEY`. Google Fonts search and general downloads require `GOOGLE_FONTS_API_KEY`;
without one, `google-font-assets` v0.2.0 accepts only exact `Noto Sans SC` / `regular` and verifies the font and OFL license against an immutable official noto-cjk revision.
Mixkit downloads are resolved from current listing/item pages.
GitHub plugin downloads require a public repository with a recognized SPDX license identifier.
This repository does not redistribute third-party media, templates, or plugin binaries.

Download tools can overwrite existing files with the same generated name in
`output_dir`; use a new or empty directory. Their current schemas mark them
non-destructive despite this behavior. Google Fonts replaces the font and license
separately, so a later failure can leave only one file updated.

## Showcases

### Pexels video assets

![Stock video discovery, licensed download, and verified editing handoff](docs/images/pexels-video-assets-showcase.webp)

### Mixkit free assets

![Free video, audio, and template discovery with license-gated downloads](docs/images/mixkit-free-assets-showcase.webp)

### Game icons assets

![Game icon search, attribution capture, and HUD asset handoff](docs/images/game-icons-assets-showcase.webp)

### Google font assets

![Font family selection, license download, and game UI typography result](docs/images/google-font-assets-showcase.webp)

### GitHub release plugins

![Licensed release inspection, SHA-256 calculation, and manual plugin review](docs/images/github-release-plugins-showcase.webp)

These are original workflow illustrations; no third-party thumbnails, logos, or interface captures
are reproduced.

## Validate

```bash
python tests/smoke_test.py
```
