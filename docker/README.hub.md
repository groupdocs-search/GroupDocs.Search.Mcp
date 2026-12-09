# GroupDocs.Search MCP Server

**[Product page](https://products.groupdocs.com/search/mcp/)** · [Documentation](https://docs.groupdocs.com/search/mcp/) · [Source](https://github.com/groupdocs-search/GroupDocs.Search.Mcp)

Index folders of PDF, Office, email, archive, and 70+ other document formats and run full-text,
boolean, phrase, fuzzy, and date-range search over them from Claude, Cursor, GitHub Copilot, and any
other MCP agent — **locally, your files never leave the container**.

## Quick start

```bash
docker run --rm -i \
  -v $(pwd)/documents:/data \
  groupdocs/search-net-mcp:latest
```

The index is kept in `/data/.groupdocs-search-index`, so it survives `--rm` with the same volume. For a
read-only documents mount, add `-v <dir>:/index -e GROUPDOCS_MCP_INDEX_PATH=/index`.

## Use with Claude Desktop

```json
{
  "mcpServers": {
    "groupdocs-search": {
      "command": "docker",
      "args": ["run", "--rm", "-i", "-v", "/path/to/documents:/data", "groupdocs/search-net-mcp:latest"]
    }
  }
}
```

## Tools

- **add_to_index** — index a file, a folder (recursively), or the whole documents folder
- **search** — documents matching a query, ranked by relevance, with occurrence counts
- **get_text_fragments** — matching passages with surrounding words, ready to quote
- **update_index** — pick up changed, new, and deleted files
- **remove_from_index** — drop an indexed path from the index; files on disk are untouched
- **create_index** — create, open, or recreate a named index (`contracts`, `hr/2026`)
- **get_index_info** — document count, indexed paths, version, and the other indexes
- **get_license_status** — active licensing mode, engine version, metered consumption

## Tags & environment

- Tags: `latest` + an immutable version tag per release (e.g. `26.12.1`). Platforms: `linux/amd64`,
  `linux/arm64`. Also on GHCR: `ghcr.io/groupdocs-search/search-net-mcp`.
- `GROUPDOCS_MCP_STORAGE_PATH` (default `/data`), `GROUPDOCS_MCP_OUTPUT_PATH` and
  `GROUPDOCS_MCP_INDEX_PATH` (optional), `GROUPDOCS_LICENSE_PATH` — mount your license and point at it
  to leave evaluation mode.
- `GROUPDOCS_METERED_PUBLIC_KEY` / `GROUPDOCS_METERED_PRIVATE_KEY` — metered (pay-per-use) licensing;
  pass the private key from the environment.

Full docs, one-click installs for other clients, and licensing details:
**https://docs.groupdocs.com/search/mcp/**
