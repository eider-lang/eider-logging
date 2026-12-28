# eider-logging: reference

The [README](../README.md) has the introduction and complete examples.

- A `Logger` has a minimum level and the fields every record carries (`with`); each call adds its own. Values are typed (`text`, `int`, `uint`, `flag`, `error`), so the JSON has strings, numbers and booleans. Records go to stderr (`new`), stdout (`to_stdout`) or memory (`to_memory`); each line is one write.
- Levels: Debug, Info, Warn, Error and **Off**, above them all: `logging.off()` (or any logger whose minimum is `Off`) writes nothing.
- **Tests**: `let mem = logging.memory()` and `logging.to_memory(logging.Debug, mem)` keep the records in a list instead of writing them. `mem.records()` gives each record's level, message and fields (`field("addr")` is the JSON text of one), `mem.lines()` the JSON lines with the time zeroed so they are the same on every run; `len`, `clear`. Loggers made from one another share the sink, and so may tasks and threads.
- **Context**: `lg.with_context(f)` adds a function `fn() -> Fields` called for every record that is written; its fields come after the logger's and before the call's. [eider-tracing](https://github.com/eider-lang/eider-tracing) puts trace and span ids on records through it (eider-lang #215): `logs.with_context(lg, current)` in its `tracing.logs` asks a `fn() -> tracing.Context` at every record, and `logs.with_span(lg, span)` adds the ids of one span with `with`.
- `format(time_ms, level, msg, base, more)` builds a line with no clock and no file; `rfc3339(ms)` writes a time.

Pure Eider; writing a record needs `io` and `clock`.

## Coming from `std/log`

It was `std/log` in Eider 0.7 and earlier; from 0.7.3 it is this package (eider-lang #216, #213).

Differences from `std/log`: the module is `logging` (`logging.new`, ...), `Level` has `Off`, `Logger` has a `ctx` field and `Dest` a `Mem` variant (build loggers with `new`, `to_stdout`, `to_memory`, not by position).
