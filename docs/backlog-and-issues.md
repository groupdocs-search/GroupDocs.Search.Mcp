# Backlog & Known Issues

Running list of ideas, planned work, and known limitations for the GroupDocs.Search MCP server.
Grouped by topic. Terse on purpose — each line is a ticket, not an essay. `[ ]` = open,
`[x]` = shipped (kept for context).

**Current surface (26.12.0):** `create_index`, `add_to_index`, `update_index`, `remove_from_index`,
`search`, `get_text_fragments`, `get_index_info`, plus Core's `get_license_status`.

**Channel: Docker/GHCR only (OCI).** The packed tool is 280.9 MiB (measured 2026-10-14), over
NuGet.org's 250 MB limit, so there is no `dnx` path. Registry entry is registered as `oci`.

---

## Known issues & limitations

Found while capturing the docs traces against 26.10.1 (2026-10-15):

- [x] P1 `get_text_fragments` leaks the absolute storage path: a match in the engine's `filename`
      field is printed as `[filename] …C:\…\docs\file.pdf…` (in Docker `/data/…`). Every other
      response is storage-relative. Map the field to `IndexPaths.ToStorageRelative` or skip it.
      *Still present on engine 26.11.0 (re-checked 2026-11-30); fixed in 26.12.0: the `filename` field prints
      the storage-relative path. Regression test `TextFragments_FileNameMatch_ShowsTheStorageRelativePath`.*
- [ ] P1 A bare `daterange(…)` matches **every** recently written file: the engine indexes the file's
      `creationdate` / `modificationdate` as fields. `content: daterange(…)` searches dates written in
      the documents. Teach `content:` in the `search` description (and consider defaulting to it).
      *Still present on 26.11.0 (2026-11-30: a bare range over 2000-2100 matched all 3 files through
      `creationdate`/`modificationdate`; `content: daterange(…)` matched none). Kept: the fix changes the tool
      description (a contract change for the docs) and needs a decision on defaulting to `content:`.*
- [ ] P2 Evaluation mode writes *"Evaluation only. Created with GroupDocs.Parser for .NET…"* into the
      indexed text of DOCX and PDF files, so it appears in fragments. Say so in the `evaluation`
      note; re-index after licensing to drop it.
      *Still present on 26.11.0 (the PDF sample's fragment carries the line). Kept: a wording change of the
      shared evaluation note, not a one-liner fix.*
- [x] P2 `search` says "ranked by relevance" but returns documents in engine order (trace: 0.023,
      0.038, 0.023). Sort `documents` by `relevance` descending, or drop the claim.
      *Still present on 26.11.0 (0.038 before 0.147); fixed in 26.12.0 - sorted before the top N is taken.
      Regression test `Documents_AreOrderedByRelevance`.*
- [ ] P3 Fragment context can run across field boundaries (a content fragment may start with the
      tail of the file-date fields, e.g. `pdf10/15/2026 22:33:46…`).
      *Not reproduced on 26.11.0 with TXT and PDF fixtures (2026-11-30); kept open until checked on the
      traces' DOCX set.*

- **Delete granularity (engine).** `Index.Delete` accepts only paths that were passed to `Add`.
  A file inside an indexed folder cannot be removed alone (`"The path is not indexed"`; the
  document-key overload refuses filesystem documents). `remove_from_index` explains and lists the
  indexed paths. Workaround: index files or sub-folders individually when per-file removal matters.
- **Unquoted multi-word queries match nothing (engine).** `quarterly revenue` → 0,
  `"quarterly revenue"` → 1 on the same index. `search` returns a `hint` in that case.
- **Fragment text can start with metadata (engine).** For TXT files the first fragment of a
  document may begin with the file's modification timestamp glued to the first word
  (`…10/14/2026 15:16:11Quarterly revenue…`). The same gluing means a phrase that starts with
  the document's first word does not match. Seen on 26.10.0 with plain-text files; not yet checked
  on DOCX/PDF. Candidate upstream report.
- **Evaluation limits are counts:** 100 documents per index (repository), 10 documents per search.
  Stated in every response.
- **One process per index folder.** Access is serialised within a server process; two server
  processes writing the same index folder are not coordinated.

## Tools & functionality

- [ ] P2 `optimize_index` — 26.10 removes deleted documents physically only on `Index.Optimize`;
      long-lived indexes with many deletions grow until optimised.
- [ ] P2 Password-protected documents — `Index.Dictionaries.DocumentPasswords` or the
      `PasswordRequired` event; needs a safe way to accept passwords.
- [ ] P2 Search options: synonyms, word forms, homophones, spelling correction as boolean flags.
- [ ] P3 Chunked search for very large indexes (`SearchOptions.IsChunkSearch`, iterate while
      `NextChunkSearchToken` is not null — the chunk count changed in 26.10).
- [ ] P3 Reverse image search (`ImageSearchOptions`) — the main use of the ONNX natives.
- [ ] P3 Cache one opened `Index` per folder for the process lifetime if open latency shows up.

## Testing & CI

- [x] P1 A release started from the Actions tab (Publish Prod, workflow_dispatch) never built the image: the tag
      the release job creates with the workflow token cannot trigger publish_docker.yml, so the registry job
      timed out on "image not on GHCR yet" (26.10.0 and 26.10.1 both hit it). The registry job now starts
      publish_docker.yml itself on a manual release (workflow-only; takes effect from master, no release needed).
- [x] P1 Run the Tests repo's docker channel against the published image — first run (26.10.0) failed on Linux with
      `Permission denied` on `/data/.groupdocs-search-index`; fixed in 26.10.1 (fixture runs `--user`, server explains the fix).
- [ ] P2 Family-wide: every image runs as uid 1654, so on Linux any write to a bind-mounted folder the user owns fails
      the same way (Parser's `extract_images` docker tests fail on it). Document `--user` in every product's Docker section.
- [ ] P2 Linux container check of image indexing (PNG / image-bearing PDF) — `libgdiplus` path.
- [ ] P2 Metered run: `get_license_status` → `metered`, then `search` with the eval cap lifted.

## Documentation & discoverability

- [ ] P1 Docs section `docs.groupdocs.com/search/mcp/` via the kit's MCP docs generator.
- [ ] P2 Launch blog post and forum announcement.
- [x] P2 Docker Hub mirror — the org has `DOCKERHUB_USERNAME` / `DOCKERHUB_TOKEN`; `docker.io/groupdocs/search-net-mcp`
      carries `26.10.1` and `latest` (verified 2026-10-15).

## Platform & infra (longer-term)

- [ ] P2 NuGet channel if a slimmer engine ships (managed DLL is 199.6 MiB on its own) — follow
      the REVERT TO NUGET notes in `publish_prod.yml`, `build.ps1`, `server.json` and the Tests repo.
