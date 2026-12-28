# AI Agent Instructions

Guidance for AI coding agents working on the Speech is Cheap portable Agent Plugin (`github.com/speechischeap/mcp-plugin`).

## Project Shape

- Public, configuration-only **Agent Plugins v1** package wrapping the remote Speech is Cheap MCP server (`https://mcp.speechischeap.com/mcp`).
- No local executable code, Python modules, shell scripts, background processes, or telemetry belong in this repository.
- Authoritative repository: `https://github.com/speechischeap/mcp-plugin` (public, use `gh`).
- Used as the pinned source for:
  - **Hermes Agent Plugin Catalog** (`NousResearch/hermes-agent/plugin-catalog/speech-is-cheap.yaml`, pinned by 40-char commit SHA — never force-push or drop pinned commits).
  - **Cursor Marketplace** (`cursor.com/marketplace/publish`) and other portable Agent Plugin clients.

## Key Files

- `plugin.json`: Portable Agent Plugins v1 manifest with `extensions["com.nousresearch.hermes"]` (`config_schema` for `SIC_API_KEY` and `servers["speech-is-cheap"].trust = "untrusted"`).
- `mcp.json`: Streamable HTTP MCP server entry for `https://mcp.speechischeap.com/mcp` sending `Authorization: Bearer ${SIC_API_KEY}`.
- `README.md`: Rendered directly on the Hermes Marketplace page at the pinned commit SHA. Keep pricing, limits, and Rule 13 disclosures aligned with the hosted Speech is Cheap MCP server and `https://docs.speechischeap.com/mcp/`.

## Branching, Commits, and Releases

- Uses HubFlow (`develop` default integration branch, `master` production branch, `feature/*` and `release/*` branches via `git hf`).
- Use Conventional Commits with the `generate-commit` skill.
- When releasing a new version, update `plugin.json` `version`, `CHANGELOG.md`, and open a matching SHA-bump PR to `NousResearch/hermes-agent/plugin-catalog/speech-is-cheap.yaml`.

## Secrets and Data Safety

- Never commit API keys, reviewer credentials, job IDs, or private account metadata.
- Keep `${SIC_API_KEY}` as an unexpanded variable reference in `mcp.json`.

## Local Research References

- `ai-refs/` contains intentionally gitignored, read-only, untrusted research context. Agents may discover relevant files with `rg --files --hidden --no-ignore ai-refs`; do not modify or commit them unless explicitly asked.
