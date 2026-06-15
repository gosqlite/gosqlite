# gosqlite

**The comprehensive, AI-ready, CGo-free SQLite stack for Go.** A pure-Go, drop-in
replacement for `mattn/go-sqlite3`, `modernc.org/sqlite`, and the `glebarez/sqlite`
gorm dialector — with first-class typed APIs for vector search, full-text search,
encryption at rest, a user-implementable VFS, a bounded page cache, and a catalog
of loadable Go extensions, all in one module.

- 📖 **Docs & guides:** <https://gosqlite.com>
- 🔎 **API reference:** <https://pkg.go.dev/gosqlite.org>
- 💻 **Source code:** <https://github.com/go-again/sqlite> (imported as `gosqlite.org`)

> ### Where the code lives
> You `import "gosqlite.org"`, but the Go module itself is hosted at
> **[`github.com/go-again/sqlite`](https://github.com/go-again/sqlite)**.
> `gosqlite.org` is a [vanity import path](https://go.dev/ref/mod#vcs-find) that
> resolves there, so the import path stays stable even if the code ever moves repos.
> You never clone or reference `go-again/sqlite` directly — `go get gosqlite.org`
> just works.

## Install

```sh
go get gosqlite.org
```

No CGo, no C toolchain, no `apk add` — it builds in `golang:alpine` and distroless
images out of the box and cross-compiles like any pure-Go module.

## Why gosqlite

- **🤖 AI / LLM-ready** — ships Agent Skills + task-oriented docs, so a coding
  assistant builds against the *real* API instead of hallucinating one.
- **📦 Comprehensive** — driver + gorm + typed vec + FTS5 + rank fusion + encryption
  + checksums + VFSes + page cache + the `ext/` catalog, versioned **together**.
- **🔀 One-line migration** — swap the import; keep your `sql.Open("sqlite3", …)`
  calls and `_*` DSN flags (translated transparently).
- **⚡ Advanced, typed, first-class** — vector & full-text search, tag-driven gorm
  sidecars, encryption, a writable custom VFS, sessions/changesets — typed here,
  DIY everywhere else.

## Quick start

### Your first query (`database/sql`)

```go
package main

import (
	"database/sql"
	"log"

	_ "gosqlite.org" // registers the "sqlite" and "sqlite3" drivers
)

func main() {
	db, err := sql.Open("sqlite", "file:app.db")
	if err != nil {
		log.Fatal(err)
	}
	defer db.Close()

	if _, err := db.Exec(`CREATE TABLE t (id INTEGER PRIMARY KEY, name TEXT)`); err != nil {
		log.Fatal(err)
	}
	// db.Query / db.Exec / db.BeginTx as usual — db is a standard *sql.DB.
}
```

### A production preset, no DSN string

```go
import sqlite "gosqlite.org"

db, _ := sqlite.OpenWAL("app.db") // WAL + busy_timeout=5s + foreign_keys=on
defer db.Close()
// db embeds *sql.DB — every database/sql method works.
```

### Typed config (pragmas, pool tuning, encryption in one value)

```go
db, _ := sqlite.Open(sqlite.Config{
	Path:         "myapp.db",
	Pragmas:      sqlite.RecommendedPragmas(),
	MaxOpenConns: 8,
})
```

The open shortcuts (`OpenInMemory` / `OpenWAL` / `OpenReadOnly` / `OpenShared`),
the typed `Config`, and typed pragma enums are covered in
**[Configuration](https://gosqlite.com/docs/guides/configuration/)**.

## Migrating from another driver

Mostly a one-line import swap — two driver names (`"sqlite"` + `"sqlite3"`) mean
code from either lineage compiles unchanged:

| Coming from | Change |
|---|---|
| `_ "github.com/mattn/go-sqlite3"` | `_ "gosqlite.org"` — `sql.Open("sqlite3", …)` keeps working |
| `_ "modernc.org/sqlite"` | `_ "gosqlite.org"` — `sql.Open("sqlite", …)` keeps working |
| `glebarez/sqlite` · `go-gorm/sqlite` | `"gosqlite.org/gorm"` — `sqlite.Open(dsn)` keeps working |

Full per-package recipes + the `_*` DSN-flag table →
**[Migrating](https://gosqlite.com/docs/guides/migrating/)**.

## What you get

One module, the whole stack:

| Import path | What it gives you |
|---|---|
| `gosqlite.org` | the driver (`"sqlite"` + `"sqlite3"`) + `Config` + hooks + backup/serialize |
| `gosqlite.org/gorm` | `gorm.Dialector` (drop-in for glebarez / go-gorm/sqlite) |
| `gosqlite.org/vec` · `…/vec/gorm` | typed sqlite-vec `Table` · tag-driven gorm sidecars |
| `gosqlite.org/fts` · `…/fts/gorm` | typed FTS5 `Index[K, V]` · tag-driven gorm sidecars |
| `gosqlite.org/fusion` | RRF rank-fusion (combine vec + fts results) |
| `gosqlite.org/vfs` (+ `crypto`, `cksm`, `mvcc`, `memdb`) | user-implementable VFS, encryption, checksums, in-memory |
| `gosqlite.org/pcache` | bounded, observable page cache |
| `gosqlite.org/sqlitex` | `database/sql` helpers + `embed.FS` migrations |
| `gosqlite.org/ext/<name>` | loadable Go extensions — `regexp`, `uuid`, `hash`, `csv`, `rtree`, … |

Browse it all at **<https://gosqlite.com>** · API reference at
**<https://pkg.go.dev/gosqlite.org>**.

## Beyond the basics

Vector and full-text search are first-class **typed** APIs — no extension wrangling,
no hand-written SQL required.

### Vector search · [`gosqlite.org/vec`](https://gosqlite.com/docs/guides/vector-search/)

```go
import (
	_ "gosqlite.org"
	"gosqlite.org/vec"
)

tbl, _ := vec.Create(ctx, db, "docs", 8, vec.Options{Metric: vec.Cosine})
tbl.BatchInsert(ctx, items)
for m, err := range tbl.KNN(ctx, query, 5) { // streaming iter.Seq2
	if err != nil {
		return err
	}
	fmt.Println(m.Rowid, m.Distance)
}
```

### Full-text search · [`gosqlite.org/fts`](https://gosqlite.com/docs/guides/full-text-search/)

```go
import (
	_ "gosqlite.org"
	"gosqlite.org/fts"
)

idx, _ := fts.New[int64, string](ctx, db, "docs", fts.Options{
	Tokenizer: fts.Porter{Base: fts.Unicode61{RemoveDiacritics: 2}},
})
idx.Insert(ctx, fts.Attr[int64, string]{Key: 1, Value: "the quick brown fox"})

matches, _ := idx.SearchSlice(ctx, fts.Term("fox"),
	fts.WithRanking(),
	fts.WithSnippet("value", "[", "]", "…", 8))
```

Combine the two with [hybrid search](https://gosqlite.com/docs/guides/hybrid-search/)
(`fusion.RRF`), turn on [encryption at rest](https://gosqlite.com/docs/guides/encryption/),
or pull from the [extension catalog](https://gosqlite.com/docs/extensions/) — it's all
in the **[docs](https://gosqlite.com)**.

## Features

Every capability has a task-oriented guide:

- [**Configuration**](https://gosqlite.com/docs/guides/configuration/) — typed `Config`, open shortcuts, typed pragma enums
- [**Vector search**](https://gosqlite.com/docs/guides/vector-search/) — typed `vec.Table` over sqlite-vec; L2 / Cosine / Dot / Hamming, quantized encodings, streaming KNN
- [**Full-text search**](https://gosqlite.com/docs/guides/full-text-search/) — typed `fts.Index` over FTS5; Porter / Unicode61 / Trigram **+ custom Go tokenizers**, BM25, snippets
- [**Hybrid search**](https://gosqlite.com/docs/guides/hybrid-search/) — `fusion.RRF` combines vector + FTS rankings
- [**gorm integration**](https://gosqlite.com/docs/guides/gorm/) — dialector + tag-driven vec / FTS5 sidecars
- [**Encryption at rest**](https://gosqlite.com/docs/guides/encryption/) — pure-Go VFS, Adiantum or AES-XTS-256, Argon2id key derivation
- [**Corruption detection**](https://gosqlite.com/docs/guides/checksums/) — pure-Go page-checksum VFS
- [**In-memory & embedded**](https://gosqlite.com/docs/guides/in-memory/) — MVCC and direct in-memory VFSes, `embed.FS` / raw-buffer databases
- [**Custom VFS**](https://gosqlite.com/docs/guides/custom-vfs/) — back a writable database with arbitrary Go storage
- [**Bounded page cache**](https://gosqlite.com/docs/guides/page-cache/) — application-controlled LRU with hit / miss / eviction counters
- [**Sessions & changesets**](https://gosqlite.com/docs/guides/sessions/) — record, apply, invert, concat changesets
- [**Hooks, backup & introspection**](https://gosqlite.com/docs/guides/hooks/) — update / authorizer / commit / trace hooks, `Backup`, `Serialize`
- [**Observability**](https://gosqlite.com/docs/guides/observability/) — per-connection counters and telemetry
- [**Window functions & custom UDFs**](https://gosqlite.com/docs/guides/window-functions/) — define them in Go
- [**sqlitex helpers**](https://gosqlite.com/docs/guides/sqlitex/) — `Save` / `Transaction` / `Execute` + an `embed.FS` migration runner
- [**Migrating**](https://gosqlite.com/docs/guides/migrating/) — drop-in recipes from mattn / modernc / glebarez / ncruces

## Extensions

Opt-in, loadable Go SQL extensions under `gosqlite.org/ext/<name>` — import explicitly
or blank-import the `/auto` sub-package. Every page below is the generated reference.

**[Scalars, aggregates & collations](https://gosqlite.com/docs/extensions/scalars/)**

| | |
|---|---|
| [`regexp`](https://gosqlite.com/docs/extensions/reference/regexp/) | RE2 `REGEXP` operator + `regexp_*` scalars |
| [`uuid`](https://gosqlite.com/docs/extensions/reference/uuid/) | `uuid()` v1–v7 (incl. DCE v2) + `uuid_str` / `uuid_blob` + extractors |
| [`hash`](https://gosqlite.com/docs/extensions/reference/hash/) | `md5` / `sha1` / `sha256` / `sha512` / `sha3` / `blake2b` / `blake3` / `xxh64` |
| [`ipaddr`](https://gosqlite.com/docs/extensions/reference/ipaddr/) | `ipcontains` / `ipfamily` / `ipnetwork` over `net/netip` |
| [`zorder`](https://gosqlite.com/docs/extensions/reference/zorder/) | Morton (Z-order) encoding for 2–24 dimensions |
| [`stats`](https://gosqlite.com/docs/extensions/reference/stats/) | variance / percentile / regr_* / median / mode aggregates + sliding-window inverses |
| [`unicode`](https://gosqlite.com/docs/extensions/reference/unicode/) | Unicode-aware `upper` / `lower` / `normalize` / `unaccent` + `NOCASE_UNICODE` collation |
| [`encode`](https://gosqlite.com/docs/extensions/reference/encode/) | `encode` / `decode` — base64 / base32 / base16 / ascii85 / url |
| [`text`](https://gosqlite.com/docs/extensions/reference/text/) | rune-aware `text_reverse` / `text_repeat` / `text_lpad` / `text_rpad` / `text_split` |
| [`fuzzy`](https://gosqlite.com/docs/extensions/reference/fuzzy/) | `levenshtein` / `damerau_levenshtein` / `hamming` / `jaro` / `jaro_winkler` / `soundex` / `caverphone` |
| [`decimal`](https://gosqlite.com/docs/extensions/reference/decimal/) | exact base-10 arithmetic + `decimal_sum` aggregate (`math/big`) |
| [`money`](https://gosqlite.com/docs/extensions/reference/money/) | fixed-2dp currency + `money_format` |
| [`time`](https://gosqlite.com/docs/extensions/reference/time/) | `time_unix` / `add` / `diff` / `part` / `trunc` / `format` over Go `time` |
| [`eval`](https://gosqlite.com/docs/extensions/reference/eval/) | `eval(sql[, sep])` runs dynamic SQL on the calling connection (trusted input only) |

**[Virtual tables](https://gosqlite.com/docs/extensions/virtual-tables/)**

| | |
|---|---|
| [`array`](https://gosqlite.com/docs/extensions/reference/array/) | a Go slice as a SQL table (transparent `sqlite.Pointer` path) |
| [`csv`](https://gosqlite.com/docs/extensions/reference/csv/) | CSV files/strings as tables — delimiters, affinity, `skip=N` (typed `csv.Table`) |
| [`lines`](https://gosqlite.com/docs/extensions/reference/lines/) | split a text blob/file into rows (typed `lines.Table`) |
| [`rtree`](https://gosqlite.com/docs/extensions/reference/rtree/) | R-Tree spatial index + custom geometry/query callbacks (typed `rtree.Table`) |
| [`series`](https://gosqlite.com/docs/extensions/reference/series/) | `generate_series(start, stop[, step])` integer sequence |
| [`closure`](https://gosqlite.com/docs/extensions/reference/closure/) | `transitive_closure` graph walker with optional depth bounds (typed `closure.Graph`) |
| [`pivot`](https://gosqlite.com/docs/extensions/reference/pivot/) | three-SELECT cross-tab — rows × columns × cell aggregate |
| [`statement`](https://gosqlite.com/docs/extensions/reference/statement/) | parametrized views with `?N` / `:name` HIDDEN bind columns |

**[Stores](https://gosqlite.com/docs/extensions/stores/)**

| | |
|---|---|
| [`bloom`](https://gosqlite.com/docs/extensions/reference/bloom/) | Bloom-filter virtual table — space-efficient set-membership testing |
| [`spellfix1`](https://gosqlite.com/docs/extensions/reference/spellfix1/) | fuzzy-text-matching virtual table (spellfix1) |

**File I/O**

| | |
|---|---|
| [`blobio`](https://gosqlite.com/docs/extensions/reference/blobio/) | incremental BLOB I/O as SQL scalars — stream large BLOBs without materializing the row |
| [`fileio`](https://gosqlite.com/docs/extensions/reference/fileio/) | read & walk files from SQL (scalar functions + a virtual table) |

Full catalog, registration patterns, and the `fs.FS` sandbox: **[Extensions](https://gosqlite.com/docs/extensions/)**.

## License

The Go module is licensed in the [code repo](https://github.com/go-again/sqlite).
The logo embeds the Go gopher by Renée French (CC BY 3.0).
