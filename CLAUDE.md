# CLAUDE.md — OmniPath Python Client

## Project Overview

`omnipath` is a Python client for the [OmniPath](https://omnipathdb.org/) public HTTP API, a comprehensive molecular biology database of signaling pathways, protein interactions, enzyme-substrate relationships, protein complexes, and intercellular communication annotations. The package returns query results as pandas DataFrames.

**Authors:** Michal Klein (original developer), Dénes Türei (maintainer)
**License:** MIT
**Version:** 1.0.6
**Repository:** https://github.com/saezlab/omnipath-client-stable

## Build & Run

- **Build system:** setuptools + setuptools_scm, managed by `uv`
- **Run commands:** Always use `uv run python ...` (not bare `python`)
- **Python:** >=3.7 (originally), currently running on 3.12
- **Config file:** `~/.config/omnipathdb.ini`
- **Cache dir:** `~/.cache/omnipathdb/`

### Key Dependencies

`attrs`, `pandas`, `requests`, `inflect`, `wrapt`, `docrep`, `tqdm`, `packaging`, `typing_extensions`

Optional: `networkx` (for graph construction)

## Architecture

### Directory Structure

```
omnipath/
├── __init__.py                          # Package entry, exports options/clear_cache/version
├── requests.py                          # Re-exports: Enzsub, SignedPTMs, Complexes, Intercell, Annotations
├── interactions.py                      # Re-exports: all interaction dataset classes
├── constants/
│   ├── _constants.py                    # Enum base classes (FormatterMeta, PrettyEnumMixin, NoValue)
│   │                                    #   + domain enums: License, Organism, InteractionDataset
│   └── _pkg_constants.py               # Config defaults, Format, Key, Endpoint, DEFAULT_FIELD
├── _core/
│   ├── utils/
│   │   ├── _options.py                  # Options class (attrs-based config with validation)
│   │   └── _docs.py                     # DocstringProcessor (docrep) for template docstrings
│   ├── query/
│   │   ├── _types.py                    # Type aliases: Strseq_t, Organism_t, License_t, etc.
│   │   ├── _query_validator.py          # ServerValidatorMeta + per-endpoint validator enums
│   │   └── _query.py                    # SynonymizerMeta + Query enums + QueryType dispatch
│   ├── cache/
│   │   └── _cache.py                    # Cache ABC + FileCache, MemoryCache, NoopCache
│   ├── downloader/
│   │   └── _downloader.py              # HTTP client (requests + urllib3 retries + tqdm progress)
│   └── requests/
│       ├── _utils.py                    # _inject_api_method (dynamic signature generation via wrapt+exec)
│       ├── _request.py                  # OmnipathRequestMeta + OmnipathRequestABC + Enzsub, SignedPTMs
│       ├── _complexes.py               # Complexes request class
│       ├── _intercell.py               # Intercell request class
│       ├── _annotations.py             # Annotations request class (chunked download, pivot)
│       └── interactions/
│           ├── _interactions.py         # InteractionRequest base + 12 dataset-specific classes
│           └── _utils.py               # import_intercell_network() helper
└── _misc/
    └── dtypes.py                        # auto_dtype: intelligent Series/DataFrame type inference
```

### Design Philosophy

The codebase uses heavy metaprogramming to achieve:
1. **Server-driven parameter validation** — valid parameter values are fetched from the API at class creation time
2. **IDE-friendly dynamic signatures** — `get()` methods have full parameter signatures with type annotations, generated at runtime
3. **Singular/plural parameter synonyms** — users can write `organism` or `organisms`, `dataset` or `datasets`
4. **Automatic dtype conversion** — DataFrame columns are converted to bool/category/string based on class-level metadata

### Metaclass Hierarchy (5 custom metaclasses)

The metaclasses are the core complexity. They stack and combine in non-obvious ways:

1. **`FormatterMeta`** (`constants/_constants.py`) — `EnumMeta + ABCMeta`
   - Wraps enum `__new__` with `_pretty_raise_enum` to format ValueError messages nicely
   - Requires `__error_format__` class attribute
   - Used by: `PrettyEnumMixin` → `License`, `Organism`, `InteractionDataset`, `Format`, `Key`, etc.

2. **`ServerValidatorMeta`** (`_core/query/_query_validator.py`) — `EnumMeta + ABCMeta`
   - At class creation time, fetches `/queries/{endpoint}` from the OmniPath server
   - Creates `Validator` enum members from the JSON response (param name → valid values set)
   - Falls back to hardcoded member definitions if server is unreachable
   - The inner `Validator` class validates parameter values by set intersection with the haystack
   - Used by: `QueryValidatorMixin` → `EnzsubValidator`, `InteractionsValidator`, `ComplexesValidator`, `AnnotationsValidator`, `IntercellValidator`

3. **`SynonymizerMeta`** (`_core/query/_query.py`) — `EnumMeta + ABCMeta`
   - For each validator member, creates `PARAM_0` (singular) and `PARAM_1` (plural) synonyms using `inflect`
   - E.g., `DATABASES` in validator → `DATABASE_0="database"`, `DATABASE_1="databases"` in query enum
   - Used by: `Query` base enum

4. **`QueryMeta`** (`_core/query/_query.py`) — `SynonymizerMeta + FormatterMeta`
   - Combines synonym generation + error formatting
   - Used by: `Query` → `EnzsubQuery`, `InteractionsQuery`, etc.

5. **`OmnipathRequestMeta`** (`_core/requests/_request.py`) — `ABCMeta`
   - Accumulates `__string__`, `__logical__`, `__categorical__` frozensets from parent classes (for dtype conversion)
   - Calls `_inject_api_method()` on each non-abstract class to generate the `get()` method with full signature
   - Used by: `OmnipathRequestABC` → all request classes

### Query Pipeline

When a user calls e.g. `Enzsub.get(organisms="human", resources=["SignaLink3"])`:

```
User calls Enzsub.get(**kwargs)
  │
  ├─ [injected wrapper] created by _inject_api_method via wrapt
  │   Translates the fully-typed signature back to **kwargs
  │
  ▼
Enzsub()._get(**kwargs)
  │
  ├─ _modify_params()     → remove unwanted params (e.g. organism, genesymbols)
  ├─ _inject_fields()     → add default fields (sources, references, curation_effort)
  ├─ _convert_params()    → Organism enum → NCBI code, Format → callback, License handling
  ├─ _validate_params()   → for each param: QueryType.ENZSUB("param_name")(value)
  │                          → looks up Validator, intersects with haystack
  ├─ _finalize_params()   → convert all values to strings, sort keys
  │
  ▼
Downloader.maybe_download(endpoint_url, params, callback)
  │
  ├─ Build URL, compute MD5 key
  ├─ Check cache → return if hit
  ├─ HTTP GET with retries + progress bar
  ├─ Apply callback (pd.read_csv or pd.read_json)
  ├─ Store in cache
  │
  ▼
_convert_dtypes()  → columns → bool/category/string based on __logical__/__categorical__/__string__
  │
  ▼
_post_process()    → add n_sources, n_references, references_stripped columns
```

### Dynamic Method Signature Generation (`_inject_api_method`)

This is in `_core/requests/_utils.py` and is one of the trickiest parts:

1. `OmnipathRequestMeta.__new__()` calls `_inject_api_method(clazz)` for each non-abstract request class
2. It reads the query type's validator to get parameter names and type annotations (`clazz._annotations()`)
3. It builds a new `inspect.Signature` with keyword-only parameters
4. It uses `exec(f"def adapter{sig}: pass")` to create an adapter function with the exact signature
5. It uses `wrapt.decorator(adapter=wrapt.adapter_factory(argspec_factory))` to wrap the actual `_get_helper` method
6. The result: `Enzsub.get` appears to IDE/docs with all parameters typed, but internally delegates to `_get(**kwargs)`

### Import & Initialization Flow

```
import omnipath
  ├─ Options.from_config()     → reads ~/.config/omnipathdb.ini, creates global `options` singleton
  ├─ ServerValidatorMeta       → for each validator class, tries to fetch valid params from server
  │                              (with 0 retries, 0.1s timeout — fast failure to hardcoded defaults)
  ├─ SynonymizerMeta           → creates singular/plural synonyms for all parameter names
  ├─ OmnipathRequestMeta       → for each request class, injects get() method with typed signature
  ├─ _get_server_version()     → fetches /about endpoint (0.1s timeout, falls back to "UNKNOWN")
  └─ importlib.metadata        → reads package version
```

**Environment variable:** `OMNIPATH_AUTOLOAD` — if set to anything other than empty string, disables server contact at import time (`options.autoload = False`).

### Class Hierarchy for Request Types

```
OmnipathRequestABC  (metaclass=OmnipathRequestMeta)
├── CommonPostProcessor  (adds n_sources, n_references columns)
│   ├── Enzsub  (_query_type = ENZSUB)
│   │   └── SignedPTMs  (merges with interaction data for signs)
│   ├── OrganismGenesymbolsRemover  (strips organism/genesymbols params)
│   │   ├── Complexes  (_query_type = COMPLEXES)
│   │   └── Intercell  (_query_type = INTERCELL)
│   └── InteractionRequest  (_query_type = INTERACTIONS, abstract)
│       ├── CommonParamFilter  (removes dorothea/tfregulons params)
│       │   ├── PathwayExtra, KinaseExtra, LigRecExtra
│       │   ├── miRNA, TFmiRNA, lncRNAmRNA
│       ├── Dorothea, TFtarget, Transcriptional, OmniPath
│       └── AllInteractions
│           └── PostTranslational
└── Annotations  (_query_type = ANNOTATIONS, chunked download + pivot)
```

### Caching System

- **FileCache:** Pickle files in `~/.cache/omnipathdb/`, keyed by MD5 of full URL
- **MemoryCache:** In-memory dict with `copy()` on get/set
- **NoopCache:** Disabled caching
- Empty DataFrames and None values are never cached

### Configuration (`Options` class)

Uses `attrs` library with validators. Key fields:
- `url` (default: "https://omnipathdb.org")
- `license` (License enum or None)
- `password` (not persisted to config)
- `cache` (FileCache/MemoryCache/NoopCache)
- `autoload` (bool, contact server on import)
- `convert_dtypes` (bool, auto-convert DataFrame columns)
- `num_retries`, `timeout`, `chunk_size`, `progress_bar`

`Options.from_options()` creates temporary options (used as context manager for server queries with short timeouts).

## Conventions

- Private modules prefixed with `_` (e.g., `_constants.py`, `_request.py`)
- Public API surface: `omnipath.requests.*`, `omnipath.interactions.*`, `omnipath.constants.*`
- `@final` decorator on leaf request classes (from `typing` or `typing_extensions`)
- `noqa: D101` comments suppress missing docstring warnings on classes that inherit docs
- `docrep.DocstringProcessor` (`d`) manages docstring template substitution via `%(key)s` syntax
- Enum members use UPPER_CASE, their `.s` property returns the string value
- `Key` enum holds API parameter names as constants

## Related Repositories

### saezverse (architecture & planning repo)

The [saezverse](https://github.com/saezlab/saezverse) repository (locally at
`/home/denes/saezverse`) is the central coordination hub for the saezlab
software portfolio. It contains:

- **`human/packages/`** — per-package descriptions (this package:
  `human/packages/omnipath.md`)
- **`human/guidelines/`** — coding style and workflow guidelines
- **`human/decisions/`** — Architecture Decision Records (ADRs)
- **`human/plans/`** — roadmaps and specifications
- **`ai/`** — AI-generated working documents (drafts, not authoritative)
- **`skills/`** — reusable instruction sets for AI assistants

**Python coding style** (`human/guidelines/python-coding-style.md`): the
saezlab style deviates from PEP8 in several ways. Key differences:

- Spaces around `=` in function arguments: `def f(a = 1)`, `f(a = 1)`
- Extensive blank lines: 2 between functions/classes, 1 before/after blocks
- Single quotes preferred
- Napoleon (Google) docstring style with triple quotes on separate lines
- Multi-line argument lists: one element per line, trailing comma, closing
  paren on its own line
- Resource names as single words without underscores (e.g., `ProteinatlasAnnotation`)

Note: this omnipath package was written before these guidelines were
established and follows PEP8/different conventions instead.

### omnipath-server

The server-side implementation of the OmniPath REST API, locally at
`/home/denes/pypath-new/omnipath-server`. Description at
`saezverse/human/packages/omnipath-server.md`. The server reads from a
PostgreSQL database and serves the same endpoints this client consumes. Useful
for understanding the exact parameter semantics and response formats when
debugging client-side issues.

## Testing

Tests are in the `tests/` directory, run via `tox`. Use `uv run` prefix for all commands.
