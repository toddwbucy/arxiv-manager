# arxiv-manager

Standalone ArXiv API client and abstract management tool. Extracted from [HADES](https://github.com/toddwbucy/HADES) as part of a scope separation: HADES handles local RAG-Database operations, arxiv-manager handles external ArXiv API interactions.

## Status: Pre-Release Migration

This code was extracted from HADES and is **not yet functional as a standalone tool**. It still contains imports referencing HADES internals (`core.*`) that need to be replaced with local equivalents or removed. See [Work Required](#work-required) below.

## Origin

This code lived in HADES at:
- `core/cli/commands/arxiv/` — CLI command implementations (api, abstract search, sync, helpers)
- `core/tools/arxiv/` — ArXiv API client, document manager, metadata config

It was extracted because:
1. **Scope mismatch**: HADES is a local RAG-Database tool (extract, embed, store, query). External API calls to arxiv.org are out of scope.
2. **Code weight**: ~3,500 lines of arxiv-specific code in a tool whose core job is document processing and ArangoDB management.
3. **Composability**: A standalone arxiv tool composes better with HADES (`arxiv search ... | hades ingest`) than monolithic subcommands.

See: [HADES Issue #83](https://github.com/toddwbucy/HADES/issues/83) — Split arxiv external API commands into separate tool.

## Current Structure

```
arxiv_manager/
├── __init__.py
├── cli/
│   ├── __init__.py
│   └── commands/
│       ├── __init__.py      # Re-exports public functions
│       ├── api.py            # ArXiv API search and metadata fetch (176 lines)
│       ├── abstract.py       # Semantic search over synced abstracts (433 lines)
│       ├── helpers.py        # Embedding/search utilities (677 lines)
│       └── sync.py           # Abstract sync pipeline (699 lines)
├── tools/
│   ├── __init__.py
│   ├── arxiv_api_client.py   # HTTP client for ArXiv API (616 lines)
│   ├── arxiv_manager.py      # Document processing orchestrator (630 lines)
│   └── arxiv_metadata_config.py  # Sync pipeline config schema (267 lines)
```

### What Each Module Does

**`tools/arxiv_api_client.py`** — Core HTTP client for arxiv.org. Handles search queries, metadata fetching, PDF/LaTeX downloading, and XML response parsing. Classes: `ArXivAPIClient`, `ArXivMetadata`, `DownloadResult`. Zero database dependencies, pure API interaction.

**`tools/arxiv_manager.py`** — Orchestrator for full-paper PDF processing. Delegates to HADES's `DocumentProcessor` for extraction/embedding, then stores results with arxiv-specific metadata. Tightly coupled to HADES — needs significant refactoring or removal.

**`tools/arxiv_metadata_config.py`** — Configuration schema (`ArXivSyncConfig`) for the sync pipeline: batch sizes, collection names, embedder settings, validation rules. Extends HADES's `BaseConfig`.

**`cli/commands/api.py`** — CLI functions `search_arxiv()` and `get_paper_info()`. Thin wrappers around `ArXivAPIClient`. These are the cleanest candidates for standalone use.

**`cli/commands/abstract.py`** — Semantic search over the 2.8M synced abstract database: `search_abstracts()`, `search_abstracts_bulk()`, `find_similar()`, `refine_search()` (Rocchio relevance feedback). Operates on local ArangoDB collections but uses arxiv-specific schemas.

**`cli/commands/helpers.py`** — Low-level utilities: embedding generation, ArangoDB vector search, hybrid reranking, Rocchio centroid computation. Shared by abstract.py and sync.py.

**`cli/commands/sync.py`** — The sync pipeline: fetches recent papers from ArXiv API, embeds abstracts with Jina V4, stores in ArangoDB. Includes sync watermark tracking, deduplication, and batch processing. **Note:** This module stays in HADES (writes to local DB) but is included here for reference and potential dual use.

## HADES Dependencies to Decouple

These `core.*` imports need to be replaced with local equivalents:

| Import | Used By | Replacement Strategy |
|--------|---------|---------------------|
| `core.cli.output` (CLIResponse, ErrorCode, etc.) | api.py, abstract.py, sync.py, helpers.py | Create local `output.py` with same response format |
| `core.cli.config` (get_arango_config, get_config) | abstract.py, helpers.py, sync.py | Create local `config.py` reading from own config file |
| `core.database.collections` (get_profile) | helpers.py, sync.py | Inline the collection names or create local profile |
| `core.database.keys` (normalize_document_key, strip_version) | abstract.py, helpers.py, sync.py | Copy these small utility functions locally |
| `core.tools.arxiv.arxiv_api_client` | api.py, sync.py | Update import path to `arxiv_manager.tools.arxiv_api_client` |
| `core.config.config_base` (BaseConfig) | arxiv_metadata_config.py | Replace with local base or use pydantic directly |
| `core.database.arango` (ArangoHttp2Client, etc.) | arxiv_manager.py | Depends on design decision — see below |
| `core.processors.document_processor` | arxiv_manager.py | Depends on design decision — see below |

### Design Decision: arxiv_manager.py

`tools/arxiv_manager.py` is deeply coupled to HADES — it imports the document processor, ArangoDB client, and storage backends. Options:
1. **Remove it** — If this tool only handles API interactions and search, the manager isn't needed. PDF processing stays in HADES via `hades ingest`.
2. **Keep as optional** — Make it work when HADES is installed as a dependency (`pip install hades`), fail gracefully otherwise.

### Design Decision: sync.py

The sync module writes to HADES's ArangoDB, which means it needs database access. Options:
1. **Keep sync in HADES only** — This module is here for reference but the canonical version stays in HADES at `core/cli/commands/arxiv/sync.py`. The arxiv-manager tool focuses on API-only operations.
2. **Dual use** — sync.py can live in both tools, with arxiv-manager providing `arxiv sync` as a convenience command that writes to HADES's database. Requires shared config for ArangoDB connection.

## Work Required

### Phase 1: Standalone API Tool
Priority: Get `arxiv search` and `arxiv info` working independently.

1. Create local `output.py` with JSON response format (copy from HADES, ~50 lines needed)
2. Update `api.py` imports to use local output module
3. Update `tools/arxiv_api_client.py` import paths
4. Create CLI entry point (`typer` or `click` app)
5. Add `pyproject.toml` with dependencies (httpx, defusedxml, typer)
6. Test: `arxiv search "attention" --max 10` and `arxiv info 2409.04701`

### Phase 2: Abstract Search
Priority: Get local abstract search working (requires ArangoDB access).

1. Create local `config.py` for ArangoDB connection settings
2. Decouple `helpers.py` from HADES collection profiles
3. Decouple `abstract.py` from HADES key normalization
4. Test: `arxiv abstract "flash attention" --limit 10`

### Phase 3: Performance (Issue #51)
From [HADES Issue #51](https://github.com/toddwbucy/HADES/issues/51): Add parallel downloads for ArXiv batch operations.

The `ArXivAPIClient` downloads papers sequentially with a 3-second rate limit between requests. Downloading 1000 papers takes ~50 minutes just in rate-limit delays.

Proposed fix: async parallelism with a global rate limiter:
```python
import asyncio
from asyncio import Semaphore

class ArXivAPIClient:
    def __init__(self):
        self._semaphore = Semaphore(3)       # Max 3 concurrent
        self._rate_limiter = TokenBucket(rate=1/3)  # 1 req per 3s overall

    async def download_papers_parallel(self, arxiv_ids: list[str]):
        async with self._semaphore:
            await self._rate_limiter.acquire()
            return await self._download(arxiv_id)
```

Benefits: 2-3x faster bulk downloads while respecting ArXiv rate limits.

### Phase 4: Module Split (Issue #48)
From [HADES Issue #48](https://github.com/toddwbucy/HADES/issues/48): The original issue proposed splitting the monolithic `arxiv.py` into domain-focused submodules. This split has already been done (the code arrived here pre-split). However, the module boundaries may need adjustment now that the code is standalone:

- `api.py` is clean and self-contained
- `helpers.py` at 677 lines is still large — could be split into `embedding.py` and `search.py`
- `abstract.py` + `helpers.py` share a tight coupling that could be simplified

## Relationship to HADES

After this tool is functional, HADES will:
1. Keep `sync.py` (and `sync-status`) as `hades arxiv sync` — the one command that writes to local DB
2. Remove `search`, `info`, `abstract`, `bulk-search`, `similar`, `refine` subcommands
3. Abstract search becomes `hades db query --collection sync` (generic, not arxiv-specific)
4. Sync runs as a nightly cron job: `CUDA_VISIBLE_DEVICES=2 hades arxiv sync --categories cs.AI,cs.CL --batch 8`

The tools compose:
```bash
# arxiv-manager finds papers externally
arxiv search "transformer attention" --max 20

# HADES ingests them locally
hades ingest 2409.04701 2501.12345

# HADES queries the local store
hades db query "how does flash attention work"
```
