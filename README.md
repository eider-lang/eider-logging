# eider-logging

**Structured logging for [Eider](https://github.com/eider-lang/eider-lang) programs: one JSON object per line, in the style of Go's slog.**

[Reference](docs/reference.md) · [Changelog](CHANGELOG.md)

> [!WARNING]
> **Alpha.** The API changes with Eider's minor versions. JSON lines are the only format, and records go only to stderr, stdout or
> memory: there is no way yet to plug in a handler of your own.

- **Logs a machine can read.** Values are typed, so numbers and booleans stay numbers and booleans in the JSON.
- **Say it once.** A logger carries fields, such as the service name, that every record gets.
- **Whole lines.** Each record is one write, so lines from different threads don't mix.
- **Easy to test.** A memory sink keeps the records in a list, so a test can look at what was logged.
- **Trace ids on every record.** A context function adds fields when a record is written. [eider-tracing](https://github.com/eider-lang/eider-tracing) uses it for trace
  and span ids.

## Get started

You need [Eider](https://github.com/eider-lang/eider-lang#get-started) 0.12. In a project (`eider new app` makes one):

```sh
eider add logging --git https://github.com/eider-lang/eider-logging.git --version 0.12.0
```

It prints that the package uses `clock` and `io`, and grants them in `eider.toml`: writing a record needs both. Then `import logging`.

## Examples

### Write records

```rust
import logging

fn main() uses io, clock {
    let lg = logging.to_stdout(logging.Info).with(logging.fields().text("service", String.from("kv")))
    lg.info("listening", logging.fields().text("addr", String.from(":8080")).int("workers", 4))
    lg.debug("below the minimum level, so not written", logging.fields())
}
```

```text
{"time":"2026-12-28T22:52:53.517Z","level":"info","msg":"listening","service":"kv","addr":":8080","workers":4}
```

`logging.new` writes to stderr instead of stdout.

### Test what was logged

```rust
import logging

fn listen(lg: logging.Logger) uses io, clock {
    lg.info("listening", logging.fields().int("port", 8080))
}

test "listen logs its port" {
    let mem = logging.memory()
    listen(logging.to_memory(logging.Debug, mem))
    let records = mem.records()
    assert records.len() == 1
    assert records[0].msg == String.from("listening")
    assert records[0].field("port").unwrap() == String.from("8080")
}
```

```text
test listen logs its port ... ok

1 tests, 0 failed
```

## What is in the box

| Part | What it does |
|---|---|
| `new`, `to_stdout`, `to_memory`, `off` | Make a logger that writes to stderr, to stdout, to memory or nowhere |
| `debug`, `info`, `warn`, `error` | Write a record at a level. `Off` is above them all |
| `fields` with `text`, `int`, `uint`, `flag`, `error` | Typed fields |
| `with`, `with_context`, `at` | A logger with more fields, a context function or another minimum level |
| `format`, `rfc3339` | One line or one time as text, with no clock and no file |

The [reference](docs/reference.md) has the details, and what changed from `std/log` of Eider 0.7.

## Limits

Not done yet:

- A text (logfmt) handler next to JSON, a `Handler` trait to write records elsewhere (a file, syslog).
- A context function that needs capabilities (it is `fn() -> Fields`, pure).

## Development

`sh scripts/test.sh` (it fetches the dependencies and runs every `tests/*.ei` against its `.out`); `sh scripts/version.sh` checks the version files. Tested with the installed toolchain of the same MAJOR.MINOR (`eider`).

## License

Copyright 2026 klxdev. Licensed under the [Apache License, Version 2.0](LICENSE).
