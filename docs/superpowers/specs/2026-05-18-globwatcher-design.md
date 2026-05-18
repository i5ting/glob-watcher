# globwatcher Design Spec

Date: 2026-05-18

## Overview

MoonBit port of [glob-watcher v6](https://github.com/gulpjs/glob-watcher) built on top of `i5ting/chokidar`. Watches glob patterns and executes a callback upon file changes, with debouncing and queue management.

## Architecture

```
globwatcher/
  globwatcher.mbt        ← main entry: watch(), Options, GlobWatcher struct
  glob.mbt               ← GlobParser: glob pattern → (base_dir, Regexp)
  debounce.mbt           ← Debouncer: timestamp-based debounce
  queue.mbt              ← CallbackQueue: running/queued state machine
  globwatcher_test.mbt   ← blackbox tests
  globwatcher_wbtest.mbt ← whitebox tests
  moon.mod.json          ← adds i5ting/chokidar dependency
  moon.pkg               ← imports chokidar
```

### Data Flow

```
watch("src/**/*.js", opts, cb)
  │
  ├─ GlobParser.parse("src/**/*.js")
  │    → base_dir = "src/"
  │    → pattern  = Regexp("^src/([^/]+/)*[^/]+\.js$")
  │
  ├─ chokidar.watch(One("src/"), chokidar_opts)
  │    (ignored entries injected for negation globs)
  │
  ├─ watcher.on(All, fn(event) {
  │      if pattern.matches(event.path) && events.contains(event.name) {
  │        debouncer.feed(event)
  │      }
  │   })
  │
  └─ blocking_loop:
       loop {
         watcher.process()
         match debouncer.flush(now_ms()) {
           Some(event) => queue.try_run(event, cb, on_err)
           None => ()
         }
         sleep(loop_interval)
       }
```

### Module Dependencies

```
globwatcher.mbt → glob.mbt, debounce.mbt, queue.mbt, @chokidar
glob.mbt        → @regexp
debounce.mbt    → (no external deps, timestamp-based)
queue.mbt       → (no external deps)
```

## Public API

```moonbit
pub struct Options {
  delay          : Int                         // debounce ms, default 200
  queue          : Bool                        // enable queuing, default true
  events         : Array[@chokidar.EventName]  // default [Add, Change, Unlink]
  ignore_initial : Bool                        // default true
  ignored        : Array[@chokidar.Matcher]    // passed through to chokidar
  cwd            : String?                     // passed through to chokidar
  depth          : Int                         // passed through to chokidar, default MaxInt
  loop_interval  : Int                         // blocking loop interval ms, default 10
}

pub fn Options::default() -> Options

pub fn watch(
  glob     : @chokidar.WatchPaths,
  options? : Options,
  cb?      : (@chokidar.Event) -> Unit raise Error,
) -> Unit raise GlobWatcherError
```

`watch()` enters a blocking loop immediately after setup. The loop exits on SIGINT/SIGTERM (Ctrl+C). `GlobWatcherError` wraps both glob parse errors and chokidar setup errors. Callback errors are caught and forwarded as chokidar `Error` events without interrupting the loop.

For programmatic control (e.g. tests), use the lower-level `GlobWatcher` directly:

```moonbit
pub struct GlobWatcher {
  priv watcher : @chokidar.Watcher
}

pub fn GlobWatcher::new(
  glob    : @chokidar.WatchPaths,
  options : Options,
) -> GlobWatcher raise GlobWatcherError

pub fn GlobWatcher::tick(
  self : GlobWatcher,
  cb   : (@chokidar.Event) -> Unit raise Error,
) -> Unit raise GlobWatcherError   // one process() + debounce/queue cycle

pub fn GlobWatcher::close(self : GlobWatcher) -> Unit
pub fn GlobWatcher::get_watched(self : GlobWatcher) -> Map[String, Array[String]]
```

`tick()` drives one event-processing cycle without blocking — used by tests and custom loop implementations.

## Core Components

### GlobParser (glob.mbt)

Converts a glob pattern to `(base_dir: String, regex: Regexp)`.

Supported syntax:
- `**` — matches any path segment sequence
- `*` — matches any characters within a single segment
- `?` — matches a single character
- `[abc]` — character class
- `{a,b}` — brace expansion (expanded before regex conversion)
- `!` prefix — negation glob, converted to a chokidar `ignored` `Matcher` entry

Examples:
```
"src/**/*.js"  →  base_dir="src/",  regex=^src/([^/]+/)*[^/]+\.js$
"**/*.js"      →  base_dir=".",     regex=^([^/]+/)*[^/]+\.js$
"*.js"         →  base_dir=".",     regex=^[^/]+\.js$
"src/foo.js"   →  base_dir="src/",  regex=^src/foo\.js$
```

### Debouncer (debounce.mbt)

Timestamp-based debounce. No timer dependency — integrates with the blocking loop.

```moonbit
struct Debouncer {
  delay      : Int      // ms
  last_event : Int64?   // timestamp of last fed event
  pending    : Event?   // most recent pending event
}

fn Debouncer::feed(self, event : Event, now_ms : Int64) -> Unit
fn Debouncer::flush(self, now_ms : Int64) -> Event?  // returns event if delay elapsed
```

The blocking loop calls `flush()` on each iteration. When `now_ms - last_event >= delay`, the pending event is returned and the debouncer resets.

### CallbackQueue (queue.mbt)

Mirrors the JS running/queued state machine from glob-watcher v6.

```moonbit
struct CallbackQueue {
  running : Bool
  queued  : Bool
  queue   : Bool  // whether queuing is enabled (from Options)
}

fn CallbackQueue::try_run(
  self   : CallbackQueue,
  event  : Event,
  cb     : (Event) -> Unit raise Error,
  on_err : (String) -> Unit,
) -> Unit
```

Behavior:
- If `running = false`: set `running = true`, execute `cb`, set `running = false`; if `queued = true` after completion, immediately run again
- If `running = true` and `queue = true`: set `queued = true`, return
- If `running = true` and `queue = false`: drop the event

## Error Handling

| Error source | Handling |
|---|---|
| `chokidar.watch()` fails | `watch()` raises immediately, no loop entered |
| `cb` raises | Caught, forwarded as chokidar `Error` event, queue continues |
| Invalid glob pattern | `watch()` raises `GlobError` before setup |
| `watcher.process()` raises | Forwarded as `Error` event, loop continues |

```moonbit
pub(all) suberror GlobWatcherError {
  GlobError(String)      // glob parse failure
  SetupError(String)     // chokidar watch() failure (wraps ChokidarError)
}
```

## Testing

| File | Coverage |
|---|---|
| `globwatcher_wbtest.mbt` | GlobParser pattern conversions, Debouncer timestamp logic, CallbackQueue state machine |
| `globwatcher_test.mbt` | `watch()` public API: glob matching, ignore_initial, cb error propagation |

Tests use real temp directories and file operations — no chokidar mocking, matching the JS test style.

## Dependencies

`moon.mod.json` additions:
```json
"deps": {
  "i5ting/chokidar": "0.1.0"
}
```

`moon.pkg` additions:
```
import {
  "i5ting/chokidar",
  "moonbitlang/regexp",
}
```
