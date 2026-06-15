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

## License

The Go module is licensed in the [code repo](https://github.com/go-again/sqlite).
The logo embeds the Go gopher by Renée French (CC BY 3.0).
