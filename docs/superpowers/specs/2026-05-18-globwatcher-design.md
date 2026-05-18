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
  globwatcher_test.mbt   ← blackbox tests (public API)
  globwatcher_wbtest.mbt ← whitebox tests (internals)
  moon.mod.json          ← adds i5ting/chokidar dependency
  moon.pkg               ← imports chokidar + regexp
```

### Data Flow

```
GlobWatcher::new(Many(["src/**/*.js", "!src/vendor/**"]), opts)
  │
  ├─ GlobParser.parse_many([...])
  │    → positives: [{base="src/", regex=^src/([^/]+/)*[^/]+\.js$}]
  │    → ignored:   [MatchRecursivePath("src/vendor")]
  │    (array is COPIED — input not mutated)
  │
  ├─ chokidar.watch(One("src/"), chokidar_opts with merged ignored)
  │
  ├─ watcher.on(All, fn(event) {
  │      match event.name {
  │        Ready | Error | Raw =>
  │          forward directly to GlobWatcher listeners   // bypass debounce/queue
  │        _ =>
  │          if opts.events.contains(event.name) &&
  │             any_pattern.matches(event.path) {
  │            debouncer.feed(event, now_ms())           // single debouncer for ALL events
  │          }
  │      }
  │   })
  │
  └─ tick():
       watcher.process()
       match debouncer.flush(now_ms()) {
         Some(event) => queue.try_run(event, cb, on_err)
         None => ()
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

### High-level (blocking, CLI use)

```moonbit
pub fn watch(
  glob    : @chokidar.WatchPaths,
  options : Options,
  cb      : (@chokidar.Event) -> Unit raise Error,
) -> Unit raise GlobWatcherError
```

Parses globs, sets up chokidar, enters a blocking loop until SIGINT/SIGTERM. Callback errors are forwarded as `Error` events without interrupting the loop.

### Low-level (non-blocking, programmatic/test use)

```moonbit
pub struct GlobWatcher {
  priv watcher  : @chokidar.Watcher
  priv debounce : Debouncer
  priv queue    : CallbackQueue
  priv patterns : Array[GlobPattern]
  priv options  : Options
}

// Builder pattern — configure before running
pub fn GlobWatcher::new(
  glob    : @chokidar.WatchPaths,
  options : Options,
) -> GlobWatcher raise GlobWatcherError

pub fn GlobWatcher::on(
  self     : GlobWatcher,
  event    : @chokidar.EventName,
  callback : (@chokidar.Event) -> Unit,
) -> GlobWatcher   // returns self for chaining

// Drive one process+debounce+queue cycle (non-blocking)
pub fn GlobWatcher::tick(
  self : GlobWatcher,
  cb?  : (@chokidar.Event) -> Unit raise Error,
) -> Unit raise GlobWatcherError

// Block until SIGINT/SIGTERM
pub fn GlobWatcher::run(
  self : GlobWatcher,
  cb?  : (@chokidar.Event) -> Unit raise Error,
) -> Unit raise GlobWatcherError

pub fn GlobWatcher::close(self : GlobWatcher) -> Unit
pub fn GlobWatcher::get_watched(self : GlobWatcher) -> Map[String, Array[String]]
```

Usage pattern (mirrors JS):
```moonbit
let w = GlobWatcher::new(One("src/**/*.js"), Options::default())
w.on(Ready, fn(_) { /* setup done */ })
w.run(fn(event) { println(event.path) })
```

### Options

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
```

**Note on `ignored`:** JS glob-watcher accepts `Array[String]` (paths). MoonBit uses `Array[Matcher]` directly (e.g. `MatchPath("foo.js")`, `MatchRegex(re)`). Negation globs in the `glob` argument (prefixed with `!`) are automatically converted to `MatchPath` or `MatchRegex` ignored entries.

**Note on null/default overrides:** JS allows `{ ignoreInitial: null }` which does not override the default (JS-specific behavior). MoonBit's strong typing prevents null entirely — users specify `Options::default()` and change only desired fields. No special null-handling needed.

### Error types

```moonbit
pub(all) suberror GlobWatcherError {
  GlobError(String)    // invalid glob pattern
  SetupError(String)   // chokidar watch() failure (wraps ChokidarError)
}
```

## Core Components

### GlobParser (glob.mbt)

Converts a glob pattern to `(base_dir: String, positive: Regexp, is_negation: Bool)`.

Supported syntax:
- `**` — matches any path segment sequence
- `*` — matches any characters within a single segment
- `?` — matches a single character
- `[abc]` — character class
- `{a,b}` — brace expansion (expanded before regex conversion)
- `!` prefix — negation: this glob becomes a chokidar `ignored` entry

Examples:
```
"src/**/*.js"  →  base_dir="src/",  regex=^src/([^/]+/)*[^/]+\.js$
"**/*.js"      →  base_dir=".",     regex=^([^/]+/)*[^/]+\.js$
"*.js"         →  base_dir=".",     regex=^[^/]+\.js$
"src/foo.js"   →  base_dir="src/",  regex=^src/foo\.js$
"!src/foo.js"  →  negation, base_dir="src/", added to ignored
```

**Array resolution order (mirrors JS behavior):**

Given `[A, !B, C]`, processed left-to-right:
1. Collect all positive patterns as watch paths
2. Collect all negation patterns as `ignored` entries
3. If a later positive pattern `C` resolves to the same path as a negation `!B`, remove `B` from ignored — positive re-add wins

Example: `["fixtures/**/*.js", "!fixtures/changed.js", "fixtures/changed.js"]`
→ `fixtures/changed.js` IS watched (re-add overrides negation)

**Input array not mutated:** `Many(arr)` copies the input array before processing (mirrors JS `glob.slice()`).

### Debouncer (debounce.mbt)

Timestamp-based debounce. No timer dependency — integrates with the event loop.

```moonbit
struct Debouncer {
  mut delay      : Int
  mut last_event : Int64?
  mut pending    : @chokidar.Event?
}

fn Debouncer::new(delay : Int) -> Debouncer
fn Debouncer::feed(self : Debouncer, event : @chokidar.Event, now_ms : Int64) -> Unit
fn Debouncer::flush(self : Debouncer, now_ms : Int64) -> @chokidar.Event?
```

`flush()` returns the pending event and resets state when `now_ms - last_event >= delay`. Each call to `feed()` resets the timer (i.e. multiple rapid events merge into one).

**One debouncer per watcher, spans all event types.** An `Add` followed by a `Change` within the delay window produces a single callback invocation (with the most recent event). This matches JS behavior where one `debounce(onChange, delay)` is shared across all watched event types.

### CallbackQueue (queue.mbt)

Mirrors the JS running/queued state machine from glob-watcher v6.

```moonbit
struct CallbackQueue {
  mut running : Bool
  mut queued  : Bool
  queue_mode  : Bool  // from Options.queue
}

fn CallbackQueue::new(queue : Bool) -> CallbackQueue
fn CallbackQueue::try_run(
  self   : CallbackQueue,
  event  : @chokidar.Event,
  cb     : (@chokidar.Event) -> Unit raise Error,
  on_err : (String) -> Unit,
) -> Unit
```

Behavior:
- `running = false` → set `running = true`, execute `cb`, set `running = false`; if `queued = true` after completion, immediately re-run with the same event
- `running = true`, `queue_mode = true` → set `queued = true`, return
- `running = true`, `queue_mode = false` → drop the event silently

## Error Handling

| Error source | Handling |
|---|---|
| Invalid glob pattern | `GlobWatcher::new()` raises `GlobError` before any setup |
| `chokidar.watch()` fails | `GlobWatcher::new()` raises `SetupError` |
| `cb` raises | Caught by `try_run`, forwarded as chokidar `Error` event, queue continues |
| `watcher.process()` raises | Caught in `tick()`, forwarded as `Error` event, loop continues |
| `Error` event with no listener | Silently ignored (no crash), matches JS behavior |

## Test Cases

### Whitebox tests (globwatcher_wbtest.mbt)

**GlobParser:**
| # | Input | Expected output |
|---|-------|----------------|
| 1 | `"*.js"` | base=`.`, regex matches `foo.js`, not `src/foo.js` |
| 2 | `"**/*.js"` | base=`.`, regex matches `foo.js` and `src/foo.js` |
| 3 | `"src/**/*.js"` | base=`src/`, regex matches `src/foo.js` and `src/a/b.js` |
| 4 | `"src/foo.js"` | base=`src/`, regex matches exactly `src/foo.js` |
| 5 | `"*.{js,ts}"` | brace expansion: matches `foo.js` and `foo.ts` |
| 6 | `"fo?.js"` | `?` matches single char: `foo.js` yes, `fooo.js` no |
| 7 | `"[abc].js"` | char class: `a.js` yes, `d.js` no |
| 8 | `"!src/foo.js"` | is_negation=true, base=`src/` |

**GlobParser (array + negation resolution):**
| # | Input | Expected |
|---|-------|---------|
| 9 | `["a/**", "!b.js"]` | positives=[a/**], ignored=[MatchPath("b.js")] |
| 10 | `["a/**", "!b.js", "b.js"]` | positives=[a/**, b.js], ignored=[] (re-add wins) |
| 11 | `Many(arr)` input | internal array is a copy; original `arr` unchanged |

**Debouncer:**
| # | Scenario | Expected |
|---|----------|---------|
| 1 | feed at t=0, flush at t=100 (delay=200) | None |
| 2 | feed at t=0, flush at t=250 (delay=200) | Some(event) |
| 3 | feed at t=0, feed at t=100, flush at t=250 (delay=200) | None (timer reset) |
| 4 | feed at t=0, feed at t=100, flush at t=350 (delay=200) | Some(event) |

**Event routing:**
| # | Scenario | Expected |
|---|----------|---------|
| 1 | `Ready` event arrives | forwarded directly to `.on(Ready)` listeners, does NOT go through debounce/queue |
| 2 | `Error` event arrives | forwarded directly to `.on(Error)` listeners, bypasses debounce/queue |
| 3 | `Change` event arrives | goes through debounce → queue → cb |
| 4 | `Add` then `Change` within delay window | single cb invocation (debounce merges both) |

**CallbackQueue:**
| # | Scenario | Expected |
|---|----------|---------|
| 1 | `queue_mode=true`, run while idle | cb executes immediately |
| 2 | `queue_mode=true`, run while running | queued=true, runs after first completes |
| 3 | `queue_mode=false`, run while running | event dropped |
| 4 | cb raises | on_err called, running=false, queue continues |

### Blackbox tests (globwatcher_test.mbt)

All tests use a temp directory with real file operations. Each test creates a `GlobWatcher`, drives it with `tick()`, and closes it after assertion.

| # | JS test name | MoonBit scenario |
|---|-------------|-----------------|
| 1 | only requires a glob and returns watcher | `GlobWatcher::new(glob, opts)`, `tick()` after file change → `on(Change)` fires |
| 2 | picks up added files | `tick()` after file add → `on(Add)` fires |
| 3 | works with OS-specific cwd | `Options { cwd: Some("test") }`, relative glob resolved from cwd |
| 4 | accepts a callback, calls on change | `tick(cb)` after change → cb called with Change event |
| 5 | accepts a callback, calls on add | `tick(cb)` after add → cb called with Add event |
| 6 | waits for completion before running again | queue: cb occupies `running`, second event queued, fires after first cb returns |
| 7 | emits error when cb fails, handler attached | cb raises, `on(Error)` handler receives error |
| 8 | does not crash when cb fails, no handler | cb raises, no Error listener → no panic |
| 9 | allows disabling queue | `Options { queue: false }`, second event while running → dropped |
| 10 | allows adjusting delay | `Options { delay: 50 }`, change debounce window |
| 11 | passes ignoreInitial=false to chokidar | existing files trigger cb on first `tick()` |
| 12 | null options don't override defaults | N/A in MoonBit (strong typing); equivalent: `Options::default()` with no modification preserves `ignore_initial=true` |
| 13 | watches exactly given event | `Options { events: [Add] }`, change file → cb NOT called; add file → cb called |
| 14 | accepts multiple events | `Options { events: [Add, Change] }`, both fire |
| 15 | can ignore a glob (negation) | `watch([glob, !file])` → changing ignored file does NOT trigger cb |
| 16 | re-add after negation | `watch([glob, !file, file])` → re-added file triggers cb |
| 17 | does not mutate globs array | input `Array[String]` unchanged after `GlobWatcher::new()` |
| 18 | passes ignored option to chokidar | `Options { ignored: [MatchPath(f)] }` → changing f does NOT trigger cb |
| 19 | ignoring globs works with cwd | `watch(["fixtures/**", "!fixtures/*.js"], cwd="test")` → .js changes ignored |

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

options(
  targets: {
    "globwatcher.mbt": [ "native", "llvm" ],
    "glob.mbt": [ "native", "llvm" ],
    "debounce.mbt": [ "native", "llvm" ],
    "queue.mbt": [ "native", "llvm" ],
    "globwatcher_test.mbt": [ "native", "llvm" ],
    "globwatcher_wbtest.mbt": [ "native", "llvm" ],
  }
)
```
