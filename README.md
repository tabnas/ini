# @tabnas/ini

<!-- tabnas-badges -->
[![npm](https://tabnas.github.io/status/badges/ini-npm.svg)](https://www.npmjs.com/package/@tabnas/ini)
[![CI](https://github.com/tabnas/ini/actions/workflows/ci.yml/badge.svg)](https://github.com/tabnas/ini/actions/workflows/ci.yml)
[![go](https://tabnas.github.io/status/badges/ini-go.svg)](https://pkg.go.dev/github.com/tabnas/ini/go)
[![crates.io](https://tabnas.github.io/status/badges/ini-crate.svg)](https://crates.io/crates/tabnas-ini)
[![tabnas standard](https://tabnas.github.io/status/badges/ini-standard.svg)](https://tabnas.github.io/status/)
<!-- /tabnas-badges -->

A [jsonic](https://github.com/tabnas/jsonic) syntax plugin that parses
[INI](https://en.wikipedia.org/wiki/INI_file) files into objects / maps
with sections, dot-nested keys, `[]` arrays, multiline values, and
inline comments. Available for TypeScript, Go, and Rust.

Docs, guides, the error reference and the playground: **[tabnas.dev](https://tabnas.dev)**.

It is a plugin on the [tabnas](https://github.com/tabnas/parser) engine:
the grammar is declarative data, the same for all three language
ports.

## Install

```bash
# TypeScript / JavaScript
npm install @tabnas/ini @tabnas/parser @tabnas/jsonic @tabnas/hoover

# Go
go get github.com/tabnas/ini/go@latest

# Rust
cargo add tabnas-ini
```

## Example

**TypeScript**

```js
import { Tabnas } from '@tabnas/parser'
import { jsonic } from '@tabnas/jsonic'
import { Ini } from '@tabnas/ini'

const j = new Tabnas().use(jsonic).use(Ini)

j.parse('[server]\nhost = localhost\nport = 5432\ntags[] = a\ntags[] = b')
// => { server: { host: 'localhost', port: '5432', tags: ['a', 'b'] } }
```

**Go**

```go
result, _ := tabnasini.Parse("[server]\nhost = localhost\nport = 5432\ntags[] = a\ntags[] = b")
// map[string]any{"server": map[string]any{
//   "host": "localhost", "port": "5432", "tags": []any{"a", "b"}}}
```

**Rust**

```rust
let value = tabnas_ini::parse("[server]\nhost = localhost\ntags[] = a\ntags[] = b")?;
// {"server":{"host":"localhost","tags":["a","b"]}}
```

The Rust crate lives in [`rs/`](rs/). Its front page is
[`rs/README.md`](rs/README.md).

INI values are strings by default; the keywords `true`/`false`/`null`
resolve to their host types.

## Reading from a reader

`make` in TypeScript and Rust and `MakeJsonic` in Go build the parser
whole and declare the engine's `lex.window`, so that the engine's reader
entry point, `parseReader`, `ParseReader` or `parse_reader`, reads INI a
window at a time rather than whole. It gives the value and the errors
that a parse of the same text gives.

## Documentation

Four-quadrant docs per language:

| | TypeScript | Go |
|---|---|---|
| Tutorial (learn) | [ts/doc/tutorial.md](ts/doc/tutorial.md) | [go/doc/tutorial.md](go/doc/tutorial.md) |
| How-to guide (recipes) | [ts/doc/guide.md](ts/doc/guide.md) | [go/doc/guide.md](go/doc/guide.md) |
| Reference (API, options, syntax) | [ts/doc/reference.md](ts/doc/reference.md) | [go/doc/reference.md](go/doc/reference.md) |
| Concepts (how it works) | [ts/doc/concepts.md](ts/doc/concepts.md) | [go/doc/concepts.md](go/doc/concepts.md) |

The Go [concepts](go/doc/concepts.md#differences-from-the-ts-version)
also covers how the Go port differs from TypeScript.

This repository contains:

| Path | Description |
|---|---|
| [`ts/`](ts/) | TypeScript / JavaScript implementation (`@tabnas/ini`). |
| [`go/`](go/) | Go port (`github.com/tabnas/ini/go`). |
| [`rs/`](rs/) | Rust port (crate `tabnas-ini`). |
| [`test/spec/`](test/spec/) | Shared `.tsv` conformance fixtures, exercised by all three runtimes. |
| [`test/corpus/`](test/corpus/) | The third-party conformance corpus, and what the canonical runtime makes of the documents this dialect reads differently from the corpus oracle. |

## Grammar

The grammar is defined once in the top-level
[`ini-grammar.jsonic`](ini-grammar.jsonic) and embedded into all three
implementations, TypeScript ([`ts/src/ini.ts`](ts/src/ini.ts)), Go
([`go/ini.go`](go/ini.go)) and Rust ([`rs/src/lib.rs`](rs/src/lib.rs)),
by [`ts/embed-grammar.js`](ts/embed-grammar.js) (run as part of
`npm run build`). Each runtime parses that text with its own jsonic at
load time. Edit the `.jsonic` file, never the embedded copies.

The installed grammar as a railroad/syntax diagram, generated from the
live grammar with [`@tabnas/railroad`](https://github.com/tabnas/railroad):

![ini grammar railroad diagram](ts/doc/grammar.svg)

ASCII version: [`ts/doc/grammar.txt`](ts/doc/grammar.txt).

## License

MIT. Copyright (c) Richard Rodger and other contributors.
