# Moonlight Lua documentation

Complete reference for the Lua environment built into Moonlight: how scripts run,
every global function, the data types, the Instance wrappers, drawing, the limits,
the error messages and what is deliberately **not** implemented.

> ## Read this first
>
> Moonlight runs **Lua 5.4 inside Moonlight's own process**. It is not an executor
> and it is not Luau. Nothing is injected into Roblox: scripts read the game through
> external memory and draw through Moonlight's own overlay. Names borrowed from
> executors — `getgenv`, `request`, `Drawing.new`, `game:GetService`, `task.spawn` —
> are **compatibility shapes**, not claims of equivalence. Check this document
> before assuming a behaviour carries over.
>
> **Only run scripts you trust.** The standard Lua libraries `io`, `os`, `package`
> and `debug` are all present and unsandboxed: a script can read and write any file
> your user account can, spawn processes and make network requests. The filesystem
> helpers in [§3.6](#36-filesystem) are path-checked; the standard libraries are
> not. Untrusted scripts can also exfiltrate anything they can read.

<!--
  Examples fenced as ```lua are compiled by tests/portable/docs_examples_test.cxx,
  so they must stay valid Lua; signature listings use ```text instead. An example
  marked with a `docs-example: run` comment on the line above its fence is also
  EXECUTED against the compatibility bootstrap with the frame callbacks pumped,
  and what it prints is asserted on - keep those self-contained (no game,
  workspace, imgui or network) and make sure they finish inside ~20 mock seconds.
-->

## Contents

1. [Getting started](#1-getting-started)
2. [Execution model](#2-execution-model)
3. [Global API reference](#3-global-api-reference)
4. [Data types](#4-data-types)
5. [Instances: `game` and `workspace`](#5-instances-game-and-workspace)
6. [Drawing and UI](#6-drawing-and-ui)
7. [Limits and budgets](#7-limits-and-budgets)
8. [Errors and troubleshooting](#8-errors-and-troubleshooting)
9. [What is not implemented](#9-what-is-not-implemented)
10. [Examples](#10-examples)
11. [Appendix A: every global, alphabetically](#appendix-a-every-global-alphabetically)
12. [Appendix B: sUNC coverage audit](#appendix-b-sunc-coverage-audit)
13. [Appendix C: the builtin conformance test](#appendix-c-the-builtin-conformance-test)

---

## 1. Getting started

### 1.1 Folders

Moonlight creates these on startup:

| Folder | What it is |
| --- | --- |
| `C:\moonlight\scripts` | The editor's script library. Only `.lua` files are listed. |
| `C:\moonlight\workspace` | The process working directory, and the **root** for `readfile`/`writefile`/`listfiles`/… and for `loadfile`/`dofile`. |
| `C:\moonlight\configs` | Menu configuration JSON (Settings → Configurations). Not script-owned. |
| `C:\moonlight\fonts` | Optional overlay fonts. |

The workspace is **not a sandbox**. It is the only root the filesystem helpers will
touch, but standard Lua `io` and `os` are unrestricted.

### 1.2 The editor

Open **Scripts** from the navigation bar.

| Control | Behaviour |
| --- | --- |
| Sidebar | Lists `.lua` files in `C:\moonlight\scripts`, sorted. **Refresh** re-reads the folder; the filter box narrows the list. |
| **Save** / `Ctrl+S` | Saves under the name in the *Script name* box. `.lua` is appended if missing. |
| **New** | Clears the editor to a fresh script. Asks first if there are unsaved changes. |
| **Delete** | Deletes the current file after a confirmation dialog. Cannot be undone. |
| **Run** / `Ctrl+Enter` | Clears the output panel, compiles, then starts the script on the next frame. |
| **Clear output** | Empties the output panel. |
| **No deadline** | Lua runs until it yields, returns or errors; a script that never yields hangs the overlay until restart. See [§2.4](#24-no-execution-deadline). |
| Status line | `Ln`, `Col`, line count and the last action's message. |

Details worth knowing:

- The tab title shows `*` while the buffer differs from the saved file. Opening
  another script or pressing **New** with unsaved changes asks *Discard changes?*
- Saves are atomic: the text goes to `name.lua.tmp`, then replaces the target. A
  failed save removes the temp file and reports *Could not save …*
- **Save will not silently overwrite a different script.** Saving under a name that
  already exists while another file is open reports *A script with that name already
  exists.* Overwriting the file you already have open is allowed.
- Filenames must be ≤ 120 characters, contain no path separators or `:*?"<>|`, and
  not end in a dot or a space. Otherwise: *Enter a valid filename without path
  separators.*
- Opening a script larger than 1 MB is refused.
- Shortcuts only fire while the menu window has focus.

### 1.3 What happens when you press Run

1. The output panel is cleared.
2. The source is **compiled immediately**, so a syntax error is reported at once as
   `[ERROR]` plus the compiler message, and nothing runs.
3. The compiled chunk is started **inside `task.spawn`**, so it runs immediately as a
   cooperative task and can resume at later frames.

Step 3 is why top-level `task.wait()`, `request()` and `messagebox()` work in editor
scripts. It also means your script's top level is a coroutine — see
[§2.6](#26-which-apis-need-a-task).

### 1.4 The one piece of Luau syntax that is translated

Before compiling, the editor rewrites compound assignment on a **standalone
variable**:

```textcount += 1        -->  count = count + 1
count -= 1        -->  count = count - 1
```

Rules, because this is a targeted rewrite and **not a Luau parser**:

- Only bare identifiers. `t.x += 1`, `t[1] += 1` and `self.hp -= 5` are left
  untouched and then fail to compile.
- Nothing inside `--` comments, `--[[ … ]]` long comments, `[[ … ]]` long strings or
  quoted strings is rewritten.
- `*=`, `/=`, `%=`, `..=` and every other Luau-only operator are not translated.
- Luau type annotations, `continue`, `if` expressions and `::Type` syntax are not
  supported at all.
- The rewrite happens **only in the editor's Run path**. `execute()`, `loadstring()`
  and `loadfile()` compile the text exactly as given.

---

## 2. Execution model

### 2.1 One VM, one thread

There is a single Lua state, created the first time you press **Run**. Every
callback — frame callbacks, scheduled tasks, signal listeners — executes on the
overlay's frame thread. The only things on other OS threads are HTTP and
message-box workers, and they never touch Lua; scripts interact with them through
non-blocking start/poll pairs.

`game` and `workspace` are bound to the addresses captured **at VM creation** and
are never re-bound. Consequences:

- If Moonlight was not attached to a game yet when you first ran a script, `game`
  and `workspace` are `nil` for the rest of the session.
- After you switch games, they still hold the previous DataModel's addresses and
  will read stale memory. Restart Moonlight to re-bind them.

### 2.2 Frame callbacks: `on_frame`

```lua
local id = on_frame(function()
    -- runs every rendered frame
end)

remove_frame(id)   --> boolean: true if it was registered
```

- Called every frame, in registration order.
- **Not a coroutine.** It cannot yield, so `task.wait`, `request`, `messagebox` and
  `signal:Wait()` all error inside it. Start a task instead.
- An error is caught and printed as `[frame] <message>`; the callback stays
  registered and keeps running next frame.
- Keep it cheap: everything registered here runs on every frame of the overlay.
- Use it for drawing and for reading values you need continuously.

### 2.3 Cooperative tasks: `task`

| Call | Returns | Notes |
| --- | --- | --- |
| `task.spawn(fn, ...)` | the coroutine | Runs **immediately**. Extra arguments are passed to `fn`. |
| `task.defer(fn, ...)` | the coroutine | Same, but starts on the next frame. |
| `task.delay(seconds, fn, ...)` | the coroutine | Waits, then calls `fn(...)`. |
| `task.wait(seconds?)` | elapsed seconds | Only inside a task. `seconds` defaults to 0. |
| `task.cancel(thread)` | – | Closes a suspended task. |
| `queue_on_teleport(source)` | `true`, or `false, reason` | Queues source for the next usable game-context generation; details below. |

Global aliases: `spawn` (behaves like `task.defer`), `wait`, `delay`.

Behaviour:

- All tasks resume from the scheduler's own frame callback, at frame boundaries.
- `task.spawn` runs its body right away, the way Roblox does, so `task.spawn(f)` and
  `f()` differ only in that `f` gets a coroutine that can `task.wait` and `request`.
- `task.defer` and the legacy global `spawn` only queue the job; it starts on the next
  frame, so work spawned inside a frame never runs in that same pass.
- `task.wait(0)` resumes next frame. `task.wait(n)` resumes at the first frame at
  least `n` seconds later, and returns how long actually elapsed, so
  `local t = task.wait(1)` may return `1.016`.
- `task.wait` errors with *task.wait requires a task coroutine* outside a task, and
  with *invalid wait duration* for `nan`, `inf` or `-inf`.
- `task.cancel` errors on the currently running task (*cannot cancel the running
  task*) and on a thread that is not scheduled or already finished. It releases any
  pending signal wait and closes the coroutine, so its to-be-closed variables run.
  It cannot interrupt an in-flight HTTP request.
- A task that errors prints `[task] <message>` and is dropped.
- These are approximations of Roblox's `task` library, not engine tasks. There is no
  real parallelism and no engine frame ordering guarantee relative to the game.

`queue_on_teleport(source)` copies a Lua source string into a bounded FIFO for the
next game-context generation. It accepts scripts up to 1 MiB, with a queue cap of
16 scripts and 4 MiB total. It returns `true` on acceptance, or `false, reason`
when a bound is exceeded. It does not execute in the current context: camera- or
Lighting-only refreshes do not advance the game-context generation. The render
thread waits until the new context is usable and the complete reference set remains
unchanged for 500 milliseconds. Before scheduling queued source, Moonlight rebinds
the top-level `game` and `workspace` values. Stored Instance userdata and script
variables are not rewritten; reacquire them after the transition. The FIFO batch
is removed when scheduled, even if compilation or scheduling fails; those errors
appear in the script output and are not retried. Scripts queued while a queued
script runs target the following game-context change. Portable tests cover the
context identity and capacity policy, not a live Windows teleport.

### 2.4 No execution deadline

There is no wall-clock budget and no instruction hook: a script runs until it
yields, returns or errors. That is the whole contract, and it has one consequence
worth reading twice:

- A script that never yields — `while true do end`, or a loop with no `wait()` —
  **hangs the overlay until Moonlight is restarted**. The frame callback that
  resumes your tasks is the overlay's own frame; nothing can interrupt Lua from
  outside the VM, and the interrupt that used to exist was removed on purpose.
- Everything else still yields as before: `task.wait`, `wait`, HTTP and message
  boxes are start/poll pairs, so a script that yields regularly never blocks the
  menu no matter how long it runs overall.
- Time inside a single C call was never interruptible in the first place; that
  is unchanged and is why the blocking APIs are non-blocking pairs.

The practical rule is therefore not "yield to stay under a budget" but "yield or
lose the overlay": put `task.wait()` in every loop, and use `on_frame` for
per-frame work. The scheduler still abandons nothing on its own — a scheduled
task that stops reporting simply stops being resumed, and the built-in
conformance panel abandons silent cases by its own pass budget, independent of
any of this.

### 2.5 Signals

`RunService.RenderStepped`, `RunService.Heartbeat`, `RunService.Stepped`,
`UserInputService.InputBegan` and `UserInputService.InputEnded` expose approximate
`:Connect(fn)`, `:Disconnect()` and `:Wait()`.

```lua
local rs = game:GetService('RunService')
local connection = rs.RenderStepped:Connect(function(dt)
    -- dt = seconds since the previous frame
end)

print(connection.Connected)   --> true
connection:Disconnect()
print(connection.Connected)   --> false
```

- `Stepped`, `RenderStepped` and `Heartbeat` fire every frame, in that order, each
  with `dt` (clamped to ≥ 0). They are the same frame tick, not three engine steps.
- `InputBegan`/`InputEnded` fire when a key or mouse button changes state **and**
  the Roblox window owns the foreground, or the overlay window does while the menu
  is open. The callback receives an input table and `false`:

  ```lua
  uis.InputBegan:Connect(function(input, gameProcessed)
      print(input.KeyCode, input.UserInputType)
  end)
  ```

  `KeyCode` is the raw Windows virtual-key number, except that right shift is mapped
  to `Enum.KeyCode.RightShift`. `UserInputType` is
  `Enum.UserInputType.MouseButton1`/`MouseButton2` for the mouse buttons and `0` for
  everything else. Only these three enum entries exist.
- `:Wait()` yields the calling task and returns the emitted arguments. It errors
  outside a task coroutine. `task.cancel` releases a pending wait.
- Each dispatch **snapshots** its listener list: a listener disconnected during a
  dispatch is skipped, and one connected during a dispatch does not run in that same
  dispatch. A nested dispatch takes a new snapshot.
- A listener that errors prints `[signal] <message>`; the other listeners still run.

`UserInputService:IsKeyDown(key)` accepts an `Enum.KeyCode` entry or a virtual-key
number and reads Windows key state.

### 2.6 Which APIs need a task

| API | Needs a task coroutine | Error if not |
| --- | --- | --- |
| `request`, `http_request`, `http.request`, `syn.request` | yes | *request requires a task.spawn coroutine* — a scheduler-owned task, not just any coroutine |
| `game:HttpGet(url)` | yes | same |
| `messagebox(text, caption, flags?)` | yes | *messagebox requires a task coroutine* |
| `signal:Wait()` | yes | *signal:Wait requires a task coroutine* |
| `task.wait()` | yes | *task.wait requires a task coroutine* |
| everything else, including all drawing and filesystem calls | no | – |

Editor scripts already run in a task. Inside an `on_frame` callback, wrap the work:

```lua
on_frame(function()
    task.spawn(function()
        local body = game:HttpGet('https://example.com/data.json')
        print(json.decode(body).value)
    end)
end)
```

### 2.7 Legacy routines

`routine.create` is **disabled** and errors with *routine.create is unavailable; use
on_frame instead*: running Lua states on independent native threads while the frame
thread uses the same VM is not safe. Because nothing can create a routine, the rest
of the table — `routine.destroy(name)`, `routine.running(name)`, `routine.list()`,
`routine.wait(seconds)`, `routine.suspend(name)`, `routine.suspendall()`,
`routine.resume(name)` — is an inert compatibility stub. `routine.wait` is a plain
blocking sleep and would stall the overlay; use `task.wait`.

---

## 3. Global API reference

Standard Lua 5.4 is fully available: `string`, `table`, `math`, `coroutine`,
`utf8`, `io`, `os`, `package`, `debug`, `pcall`, `xpcall`, `select`, `next`,
`pairs`, `ipairs`, `tonumber`, `tostring`, `type`, `rawget`, `rawset`, `rawequal`,
`rawlen`, `setmetatable`, `getmetatable`, `load`, `assert`, `collectgarbage` and the
rest. Everything below is added on top.

### 3.1 Identification

```lua
identifyexecutor()   --> 'Moonlight', 'Lua 5.4 compatibility'
getexecutorname()    --> the same two values
```

### 3.2 Output

```lua
print(...)        -- appends to the editor output panel
printl(...)       -- alias of print
warn(...)         -- alias of print (not Luau's warn: no channel, no yellow text)
errorl(...)       -- alias of print; it does NOT raise
clear_output()    -- empties the output panel
```

Arguments that are not strings are printed as `<non-string>`, tab-separated. The
output buffer is capped at 64 KiB and drops the oldest text first. Prefixes you will
see: `[ERROR]` (compile failure), `[task]`, `[frame]`, `[signal]`, `[compat]`.

`error` remains the standard Lua function and raises.

### 3.3 Loading and running code

```textloadstring(source, chunkname?)  --> fn           | nil, message
execute(source)                 --> runs now, raises on error
```

- `loadstring` compiles **text only**; bytecode is rejected. `chunkname` defaults to
  `=(loadstring)`. It returns `nil` plus the message instead of raising.
- `execute` compiles and runs immediately, in the calling frame, and raises
  a Lua error on failure. Use `pcall(execute, src)` if you want to handle it.
- Neither applies the editor's `+=`/`-=` rewrite.
- `loadfile` and `dofile` are **overridden** to follow the filesystem rules of §3.3
  and §4: they take a workspace-relative path, compile **text only** (bytecode is
  refused), and are bounded by the same 8 MiB read limit. `loadfile` returns `nil` plus
  the message on failure; `dofile` raises it. They never touch anything outside the
  workspace, so a `..\..\` path or an absolute one is refused exactly as it is for
  `readfile`.

### 3.4 Environments

```text
getgenv()             --> the global table
getfenv(fn)           --> fn's _ENV, or the global table if it has none
getfenv(0)            --> the global table
setfenv(fn, table)    --> fn; raises 'function has no _ENV upvalue' if it has none
getrawmetatable(v)    --> debug.getmetatable (ignores __metatable)
setrawmetatable(v, t) --> debug.setmetatable
setreadonly(t, readonly?)  --> t; readonly defaults to true
isreadonly(v)         --> boolean (false for anything that is not a table)
checkcaller()         --> true: every thread in this VM is Moonlight's
isexecutorclosure(fn) --> boolean, same test as iscclosure
newcclosure(fn)       --> a C closure that forwards to fn
cloneref(value)       --> a distinct reference to the same object
getreg()              --> the LOCAL Lua registry, not Roblox's
touserdata(number)    --> a light userdata holding that pointer value
islclosure(fn)        --> boolean, local Lua closures
iscclosure(fn)        --> boolean, local C functions
clonefunction(fn)     --> a copy of a local Lua closure, sharing its upvalues
debug.getupvalues(fn) --> array of upvalue VALUES, 1-based
```

`setreadonly` installs a `__newindex` guard that raises *attempt to modify a
readonly table*, preserving the other metamethods, and `setreadonly(t, false)`
restores the original metatable. Lua only calls `__newindex` for keys a table does
not already hold, so **assigning an existing key still succeeds** — that is a
limitation of the language, not of this helper. `isreadonly` reports the flag
Moonlight set, and returns false for non-tables.

`newcclosure` returns a C closure that forwards its arguments and results to the Lua
function, so the result reports as a C closure (`iscclosure`/`isexecutorclosure`
true, `islclosure` false) and its Lua upvalues are no longer directly inspectable. A
function that is already a C function is returned unchanged. `cloneref` copies
userdata that owns no resource — Instances here are value-like, holding an address,
so a clone is a **distinct reference to the same instance**: `==` holds and
`rawequal` does not. Tables and other values are returned as they are, and userdata
with a `__gc` (HTTP and message-box tokens) is returned unchanged rather than
copied, because a copy would release the same resource twice.

`checkcaller` answers for this VM rather than for Roblox's: every thread here belongs
to Moonlight, so it is always `true`. `isexecutorclosure` is `iscclosure`, because
every C closure in this VM was created by Moonlight.

These are **not** Roblox environments. `getgenv()` is Moonlight's own global table,
shared by every script in the session. `setfenv` replaces a closure's `_ENV`
upvalue, and because `clonefunction` shares upvalues, changes can be visible to
other closures. `touserdata` builds a pointer value; it does not read memory.
`clonefunction` rejects C functions (*Lua function expected*) and cannot clone
Roblox closures — there are none. `debug.getupvalue` (singular) keeps Lua 5.4's
`name, value` convention, not UNC's.

### 3.5 Scheduling

See [§2.3](#23-cooperative-tasks-task) and [§2.2](#22-frame-callbacks-on_frame).
Summary: `task.spawn`, `task.defer`, `task.delay`, `task.wait`, `task.cancel`,
`spawn`, `wait`, `delay`, `on_frame`, `remove_frame`, and the session-aware
`queue_on_teleport` integration described in [§2.3](#23-cooperative-tasks-task).

### 3.6 Filesystem

All paths are **relative to the workspace root**. Absolute paths, `..`, drive
letters and symbolic links are rejected, and destructive operations cannot target
the workspace root itself.

```lua
readfile(path)                 --> string (binary-safe)
writefile(path, data)          --> creates or truncates
appendfile(path, data)         --> appends
isfile(path)                   --> boolean
isfolder(path)                 --> boolean
listfiles(folder)              --> array of workspace-relative paths
makefolder(path)               --> creates the folder and any missing parents
delfile(path)                  --> deletes one file
delfolder(path)                --> deletes a folder and everything in it
getcustomasset(path)           --> 'file:///…' URI for an existing file
getsynasset(path)              --> legacy alias of getcustomasset
```

- Data and files are limited to 8 MiB; a listing is limited to 4096 entries.
- `readfile` on a missing path raises *filesystem: file not found*; `isfile` and
  `isfolder` return `false` instead of raising.
- `appendfile` checks the resulting size before writing.
- `listfiles` returns paths relative to the workspace root with forward slashes
  (`subdir/file.txt`), including folders. Order is unspecified. A missing folder
  raises *filesystem: folder not found*.
- `delfolder` is recursive and permanent.
- `getcustomasset` escapes spaces and `%`, `#`, `?` and returns a `file:///` URI
  pointing at **Moonlight's own workspace**, not at Roblox content. A missing file
  raises rather than returning a dead URI. Whether an asset loader accepts a local
  file URI depends on the client and is not verified.
- All errors are raised as `filesystem: <reason>`.

These checks are **not a security sandbox**: validation can race with concurrent
filesystem changes, Windows reparse points need live verification, and `io`/`os`
are unrestricted anyway.

### 3.7 HTTP

```lua
request(options)      --> result        (aliases: http_request, http.request, syn.request)
game:HttpGet(url)     --> body string   (raises on a non-2xx status)
```

`options`:

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `Url` | string | yes | Must start with `http://` or `https://`, under 8192 bytes, no NUL. |
| `Method` | string | no | Default `GET`. Case-insensitive; anything outside GET, HEAD, POST, PUT, DELETE, OPTIONS, PATCH raises *unsupported HTTP method*. |
| `Body` | string | no | Binary-safe, ≤ 2 MiB. Dropped when a redirect turns the request into a GET. |
| `Headers` | table | no | string → string. Names are validated; total ≤ 32 KiB. |
| `Cookies` | table | no | string → string, sent on this request only, ≤ 32 KiB. Do not also set a `Cookie` header. |

`result`:

| Field | Type | Notes |
| --- | --- | --- |
| `Success` | boolean | true for status 200–299 only. |
| `StatusCode` | integer | e.g. `200`, `404`, `301`. |
| `StatusMessage` | string | e.g. `OK`, `Not Found`. |
| `Body` | string | binary-safe, ≤ 16 MiB. |
| `Headers` | table | name → value. Duplicate response headers collapse into one entry. |

Behaviour:

- Requests run on background WinINet workers (up to 8 in flight, 64 outstanding) and
  never touch Lua or block the frame thread. The Lua side yields a task and polls
  once per frame.
- Must be called from a task coroutine.
- Network failures **raise**; a completed request with a bad status does not. Wrap in
  `pcall` when you want to handle both.
- **Redirects are followed**, up to 5 hops: 301, 302, 303, 307 and 308. WinINet's own
  redirect handling is disabled so the hop count, the target URL and the response cap
  stay under control. A 303 — and a 301/302 for any method that is not GET or HEAD —
  becomes a GET with the body dropped; 307 and 308 keep the method and body. Your
  headers are sent on every hop. `Location` is untrusted: a relative or
  protocol-relative target is resolved against the current URL, and anything with a
  non-HTTP scheme (`file:`, `ftp:`, `data:`), a CR/LF, a NUL or more than 8192 bytes
  is refused instead of followed. A 3xx with no usable `Location` is returned as the
  unsuccessful response it is. Exceeding the hop count raises *too many HTTP
  redirects*; a rejected target raises *redirect to a non-HTTP location*, *redirect
  URL too large*.
- Connect, send and receive timeouts are 10 seconds each, but OS and DNS behaviour
  can exceed them; they are not a total deadline.
- Cookies are not stored between requests. No fingerprint, identifier or user agent
  beyond WinINet's default is sent.
- Abandoning a request (dropping the reference) releases its result slot when the
  Lua token is garbage-collected. That does **not** cancel the running WinINet
  operation, which keeps its worker slot until it returns.
- WebSockets are not implemented.
- Windows live networking is unverified by the portable tests.

```lua
local ok, result = pcall(request, {
    Url = 'https://example.com/api',
    Method = 'POST',
    Headers = { ['Content-Type'] = 'application/json' },
    Body = json.encode({ id = 7 }),
})
if not ok then warn('request failed: ' .. tostring(result))
elseif not result.Success then warn('status ' .. result.StatusCode)
else print(json.decode(result.Body).name) end
```

### 3.8 JSON

```textjson.encode(value)     --> string
json.decode(text)      --> value
json.null              -- light userdata representing JSON null
game:GetService('HttpService'):JSONEncode(value)
game:GetService('HttpService'):JSONDecode(text)
```

- JSON `null` decodes to `json.null`, **not** Lua `nil`. Compare against it
  explicitly, and use it when you need to encode a null.
- A dense 1-based sequence becomes an array; a string-keyed table becomes an object.
- An empty table encodes as `{}`, including one decoded from `[]`.
- Mixed keys, sparse arrays, cycles, userdata other than `json.null`, functions,
  threads and non-finite numbers all raise.
- Input, output and the encoding budget are limited to 1 MiB; nesting to 64 levels.
- Invalid JSON or invalid UTF-8 raises. Large integers outside Lua's integer range
  may lose precision.
- Errors are raised as `JSON encode: <reason>`, `JSON decode: <reason>`,
  `JSON input too large` or `JSON nesting limit exceeded`.

### 3.9 Base64 and `crypt`

```lua
base64encode(data)   --> string
base64decode(text)   --> binary string
```

Aliases: `base64_encode`, `base64_decode`, `base64.encode`, `base64.decode`,
`crypt.base64encode`, `crypt.base64decode`, `crypt.base64_encode`,
`crypt.base64_decode`, `crypt.base64.encode`, `crypt.base64.decode`.

- Operates on binary Lua strings.
- Encode limit 8 MiB. Decode requires canonical padded base64, a length that is a
  multiple of 4, and rejects whitespace and malformed padding
  (*invalid base64 length*, *invalid base64 data*, *invalid base64 padding*). Decode
  input limit 11,184,812 bytes.
- **This is encoding, not encryption.** `crypt.encrypt`, `crypt.decrypt` and
  `crypt.hash` are deliberately absent — see [§9](#9-what-is-not-implemented).

### 3.10 `bit32`

Local 32-bit unsigned bitwise helpers. Arguments must be representable as Lua 5.4
integers (fractional numbers are rejected), then are reduced modulo 2³² — a
conversion that differs from Luau for some numeric inputs.

| Function | Signature | Notes |
| --- | --- | --- |
| `band` | `band(...)` | Variadic; identity is all-ones. |
| `bor` | `bor(...)` | Variadic; identity is 0. |
| `bxor` | `bxor(...)` | Variadic; identity is 0. |
| `bnot` | `bnot(x)` | |
| `btest` | `btest(...)` | `band(...) ~= 0`. |
| `lshift` | `lshift(x, n)` | Negative `n` shifts right; `|n| >= 32` gives 0. |
| `rshift` | `rshift(x, n)` | Logical; negative `n` shifts left; `|n| >= 32` gives 0. |
| `arshift` | `arshift(x, n)` | Arithmetic; sign-fills; `n >= 32` gives all-ones or 0. |
| `lrotate` | `lrotate(x, n)` | `n` is taken mod 32, negative allowed. |
| `rrotate` | `rrotate(x, n)` | Same. |
| `extract` | `extract(x, field, width?)` | `field` 0–31, `width` 1…(32−field), default 1. |
| `replace` | `replace(x, v, field, width?)` | Same field rules. |
| `byteswap` | `byteswap(x)` | |
| `countlz` | `countlz(x)` | Leading zero bits. |
| `countrz` | `countrz(x)` | Trailing zero bits. |

Results are returned as non-negative Lua integers. These do not touch Roblox's VM.

### 3.11 Input, focus and clipboard

**Queries** (never blocked by focus):

```lua
tick()                  --> number, monotonic seconds (NOT os.time, NOT a Unix timestamp)
get_screen_size()       --> width, height of the overlay's display surface
get_mouse_position()    --> x, y
iskeypressed(vk)        --> boolean; vk must be 1–255
ismouse1pressed()       --> boolean, left button held
ismouse2pressed()       --> boolean, right button held
isrbxactive()           --> boolean, the attached Roblox process owns the foreground
isgameactive()          --> alias of isrbxactive
iswindowactive()        --> boolean, Moonlight's own process owns the foreground
getclipboard()          --> text, ok
```

`get_mouse_position` converts the desktop cursor position into the Roblox window's
client space when a window titled `Roblox` exists; otherwise it returns raw desktop
coordinates. `tick()` comes from a monotonic clock with an unspecified epoch, so use
it for durations, never for wall-clock time — use `os.date`/`os.time` for that.

**Synthetic input.** Every one of these returns a boolean saying whether Windows
accepted the event, and **only sends while the attached Roblox process owns the
foreground window**. Presses and releases are separate calls: always release what
you press. Click pairs do not sleep between down and up.

```lua
keypress(vk)      keyrelease(vk)      keyclick(vk)   keytap(vk)  -- keytap is an alias
mouse1click()     mouse1press()       mouse1release()
mouse2click()     mouse2press()       mouse2release()
mousemoverel(dx, dy)      -- relative movement, pixels
mousemoveabs(x, y)        -- absolute, DESKTOP pixels, negative virtual-monitor coords allowed
mousescroll(amount)       -- Windows wheel units; 120 is one notch
setclipboard(text)        -- aliases setrbxclipboard, toclipboard
```

Virtual keys must be 1–255. `setclipboard` stores UTF-8 as Windows Unicode
clipboard text and rejects NUL bytes and strings over 1 MiB. `getclipboard` returns
the text plus a success boolean. `gethwid` and its aliases are not implemented.

### 3.12 Message boxes

```textlocal button = messagebox(text, caption, flags?)
```

Yields the calling task until the dialog closes and returns the numeric Windows
result (`1` OK, `2` Cancel, `3` Abort, `4` Retry, `5` Ignore, `6` Yes, `7` No).
`flags` is the raw `MessageBox` flag word and defaults to 0 (an OK-only dialog).

- Requires a task coroutine.
- Text ≤ 4096 bytes, caption ≤ 512 bytes, flags in `0 … 0x7FFFFFFF`; otherwise
  *invalid messagebox arguments*. At most four dialogs may be active
  (*too many message boxes*).
- The dialog is created on a worker thread with no owner window, so it can appear
  behind the game.
- Text uses the **Windows ANSI code page**, so it is not Unicode-safe: characters
  outside the active code page are mangled.

### 3.13 FPS cap (experimental)

```lua
setfpscap(fps)    -- fps must be 0, or between 1 and 1000
getfpscap()       --> number
```

Writes the scheduler's frame-delay double using the current scheduler offsets and
reads it back as FPS. `0` writes a zero delay; it is **not** a guaranteed unlimited
cap, and behaviour is client-dependent. This is a one-shot external memory write,
not a verified game setting: the layout may be wrong for a given build, and a
successful write or read-back does not prove the client honours it. Errors:
*FPS must be 0 or between 1 and 1000*, *FPS cap unavailable: scheduler read/write
failed or offset is invalid*. It does not write any FFlag.

### 3.14 Luau-style helpers

```texttable.create(n, value?)  -- n integer 0…1,000,000; value fills 1..n (nil does not preallocate)
table.clear(t)           -- removes every key in place
table.clone(t)           -- shallow copy; keeps an unprotected metatable
table.find(t, value, start?)  --> index or nil
math.round(x)            -- half away from zero
math.clamp(x, lo, hi)    -- errors if lo > hi
math.sign(x)             --> 1, -1 or 0
string.split(text, separator?)  -- literal separator, default ','
unpack                   -- alias of table.unpack
```

`string.split` with an empty separator splits into **bytes**, not Unicode
characters. `table.clone` refuses a protected metatable (*cannot clone a protected
metatable*). None of these provide Luau's table freezing, capacity hints or
in-client state.

### 3.15 Screen projection

```lua
local position, onScreen = WorldToScreen(vector3)
```

Takes a table with `X`, `Y`, `Z` (a `Vector3` works) and projects it with the
current external view matrix and viewport dimensions. Returns a `Vector2` in pixels
and a boolean that is false when the visual engine is unavailable or the point falls
outside `0 … width` / `0 … height`. Points behind the camera are not rejected by the
boolean alone — check the on-screen flag and, for ESP, that the point is in front of
the camera before drawing.

---

## 4. Data types

These are local Lua tables with metatables, not Roblox datatypes. They are
approximations: no serialization, no engine-side identity, and `CFrame` keeps only
position plus an orthonormal basis derived from a look vector.

### 4.1 `Vector2` / `Vector3`

```lua
local v2 = Vector2.new(x, y)
local v3 = Vector3.new(x, y, z)
```

Fields `X`, `Y` (and `Z` on Vector3) are plain numbers. Missing arguments default
to 0.

Computed properties: `Magnitude`, `Unit` (a zero-length vector's `Unit` is
`(0,0,0)`).

Methods (called with `:`): `Dot(other)`, `Abs()`, `Ceil()`, `Floor()`, `Sign()`,
`Lerp(other, t)`, `Min(other)`, `Max(other)`, `FuzzyEq(other, epsilon?)` (epsilon
defaults to `1e-5`), `Angle(other)` (radians) and, on Vector3 only, `Cross(other)`.

Operators: `+`, `-`, unary `-`, `*` (by a number on either side, or component-wise
by another vector), `/` (by a number, or component-wise), `==` and `tostring`.

Constants: `Vector3.zero`, `Vector3.one`, `Vector3.xAxis`, `Vector3.yAxis`,
`Vector3.zAxis`.

### 4.2 `Color3`

```lua
Color3.new(r, g, b)      -- components are 0…1
Color3.fromRGB(r, g, b)  -- components are 0…255
Color3.fromHSV(h, s, v)  -- all 0…1
Color3.fromHex('#rrggbb')-- leading '#' optional; six hex digits required
```

Fields `R`, `G`, `B` in 0…1. `fromHex` raises *expected six hex digits* otherwise.
There is no `toHSV`, `Lerp` or `__eq` on colours.

### 4.3 `CFrame`

```lua
CFrame.new(x, y, z)          -- position, default look direction (0, 0, -1)
CFrame.new(vector3)          -- same, from a vector
CFrame.lookAt(position, target)
```

Fields: `Position`, `LookVector`, `RightVector`, `UpVector` (all Vector3).
Multiplication supports **Vector3 only** (`cf * v3` transforms the point); anything
else raises *CFrame multiplication supports Vector3 only*. There is no CFrame ×
CFrame, no rotation components, no `Angles`/`fromOrientation`/`toWorldSpace`.

### 4.4 `Enum`

Only these entries exist:

```textEnum.KeyCode.RightShift          --> { Value = 161 }
Enum.UserInputType.MouseButton1  --> { Value = 1 }
Enum.UserInputType.MouseButton2  --> { Value = 2 }
Enum.RaycastFilterType.Exclude   --> 0
```

Everywhere else, use raw Windows virtual-key numbers.

### 4.5 `typeof`

```texttypeof(v) --> 'Vector2' | 'Vector3' | 'Color3' | 'CFrame' | 'Drawing' | 'Instance'
            | 'nil' | 'boolean' | 'number' | 'string' | 'table' | 'function'
            | 'thread' | 'userdata'
```

It recognises the compatibility types by metatable, `Drawing.new` objects, and
external Instances. Anything else falls back to Lua's `type`.

---

## 5. Instances: `game` and `workspace`

### 5.1 What an Instance is here

An Instance is a **userdata holding a remote memory address**, with a metatable that
reads fields out of the attached process on demand. It is not an engine object:

- Reads can fail, return `nil`, or return garbage if the object was destroyed.
- Instances go **stale** on respawn, teleport or a game switch. Re-fetch them.
- Comparing two Instances (`a == b`) compares addresses.
- `game` and `workspace` are bound once, when the VM is created — see
  [§2.1](#21-one-vm-one-thread).
- `typeof(instance)` is `'Instance'`; `__moon_is_instance(v)` is the internal test.

### 5.2 Methods

Available on every Instance:

| Method | Returns | Notes |
| --- | --- | --- |
| `GetChildren()` | array | Returns an **empty** list if the child span looks implausible (a stale or misaligned pointer, or more than 100,000 entries) rather than reading unbounded memory. |
| `GetDescendants()` | array | Bounded walk over at most 100,000 nodes in total; a larger tree is silently truncated. |
| `FindFirstChild(name, recursive?)` | Instance or `nil` | `recursive` walks descendants. |
| `FindFirstChildOfClass(className)` | Instance or `nil` | |
| `GetFullName()` | string | Walks at most 128 ancestors, dot-separated. |
| `IsDescendantOf(other)` | boolean | Walks at most 128 ancestors. |
| `IsA(name)` | boolean | Exact `ClassName`, plus `'Instance'` (always true) and `'BasePart'` for Part, MeshPart, UnionOperation, Seat, VehicleSeat. Nothing else — no full class hierarchy. |
| `GetService(name)` | Instance or stand-in | On `game`. See below. |

**Indexing an Instance by an unknown key returns `FindFirstChild(key)`**, so
`workspace.Map` works. A missing child gives `nil`, and so does a property this
wrapper does not implement — the two are indistinguishable.

`game:GetService(name)`:

- `HttpService` → a local table with `JSONEncode`/`JSONDecode` (no other members).
- `RunService` → the local signal stand-in from [§2.5](#25-signals).
- `UserInputService` → the local signal stand-in, plus `IsKeyDown`.
- Anything else → `FindFirstChildOfClass(name)`, falling back to
  `FindFirstChild(name)`, falling back to `nil`. There is no service creation.

### 5.3 Properties

| Class | Readable |
| --- | --- |
| any Instance | `Address` (integer), `Name`, `ClassName`, `Parent` |
| DataModel (`game`) | `PlaceId`, `GameId`, `HttpGet(url)` |
| Players | `LocalPlayer`, `GetPlayers()` (children whose `ClassName` is `Player`) |
| Player | `UserId`, `DisplayName`, `Character`, `Team`, `GetMouse()` |
| Humanoid | `Health`, `MaxHealth` |
| Workspace | `CurrentCamera` |
| Camera | `ViewportSize` (Vector2), `FieldOfView` (degrees), `CFrame`, `Position` |
| Part, MeshPart, UnionOperation, Seat, VehicleSeat | `Position`, `Size`, `CFrame`, `AssemblyLinearVelocity`, `Velocity` |
| GuiBase2d — ScreenGui, Frame, TextLabel, TextButton, TextBox, ImageLabel, ImageButton, ScrollingFrame, ViewportFrame, CanvasGroup, BillboardGui, SurfaceGui, GuiMain | `AbsoluteSize` (Vector2), `AbsolutePosition` (Vector2) |
| TextLabel, TextButton, TextBox | `Text` |
| ObjectValue | `Value` (read as an Instance address) |

`Player:GetMouse()` returns a live table with `X` and `Y` from
`get_mouse_position()`. It has no other members and no `Hit`, `Target` or events.

Any property not listed falls back to `FindFirstChild(name)`, so it returns a
child whose `Name` matches or `nil`. There is no generic property reader and no
access to hidden or unlisted fields.

The GUI classes are listed by name because an external process cannot walk the
client's class hierarchy: the class descriptor is readable, but its superclass
chain is not in the offset snapshot, so there is no way to ask "is this a
GuiBase2d". A class that is missing from the list reads `nil` for these
properties even if the client would answer. `Text` reads `nil` when the label is
longer than 512 characters — the limit of the remote string reader — and when the
snapshot does not describe the field; it never reads as an empty string, so a
script can tell "no text" from "unavailable".

Reading a shrinking-ring QTE, which is what the two Vector2 fields are for: the
label says which key, the ring says when.

```lua
local players = game:GetService('Players')
local gui = players.LocalPlayer:FindFirstChildOfClass('PlayerGui')
local qte = gui and gui:FindFirstChild('QTE')

if qte then
    for _, element in ipairs(qte:GetChildren()) do
        local label = element:FindFirstChild('Key')
        local ring = element:FindFirstChild('Circle')
        local target = element:FindFirstChild('Reference')
        if label and label.Text and ring and ring.AbsoluteSize and target and target.AbsoluteSize then
            if ring.AbsoluteSize.Magnitude < target.AbsoluteSize.Magnitude then
                -- A-Z virtual key codes are the ASCII codes of the uppercase
                -- letters, so 'Q' is 0x51. Lowercase would ask for 0x71.
                local code = string.byte(label.Text:sub(1, 1):upper())
                keypress(code)
                wait(0.1)
                keyrelease(code)
            end
        end
    end
end
```

### 5.4 Writable properties

Writing goes through raw, version-sensitive memory. It can fail, and it can
destabilise the client. Only these are supported:

| Target | Property | Value |
| --- | --- | --- |
| Part, MeshPart, UnionOperation, Seat, VehicleSeat | `Size` | Vector3, all components > 0 |
| same | `AssemblyLinearVelocity` | Vector3, finite |
| same | `CFrame` | CFrame |
| Camera | `CFrame` | CFrame |

Everything else raises `Property <name> is not writable for <class>`. A failed write
raises `Could not write <name>` / `Could not write CFrame`; non-finite components
raise *Vector3 components must be finite*; a non-positive `Size` raises *Size must be
positive*. A CFrame write is two separate writes (rotation then position) and the
rotation is reconstructed from `RightVector`/`UpVector`/`LookVector`, so it is
approximate — the client may correct it on the next frame.

There is no `Instance.new`, no `Destroy`, no `SetAttribute`, no remote events or
functions, no `FireServer`, no raycasts, no `FindPartOnRay`, no `GetPartsInPart`,
and no server-side anything.

---

## 6. Drawing and UI

### 6.1 `Drawing.new`

```lua
local line = Drawing.new('Line')     -- 'Line' | 'Square' | 'Circle' | 'Triangle' | 'Text'
```

An unsupported kind raises `unsupported drawing type: <kind>`.

Common properties: `Visible` (default true), `ZIndex` (default 0, drawn ascending),
`Color` (a `Color3`, default white), `Transparency` (0…1, default 1 = opaque),
`Thickness` (default 1).

| Kind | Properties |
| --- | --- |
| `Line` | `From`, `To` (Vector2), `Thickness` |
| `Square` | `Position`, `Size` (Vector2), `Filled` (bool), `Thickness`, `Corner` (rounding, pixels) |
| `Circle` | `Position` (Vector2), `Radius`, `Filled`, `NumSides` (0 = automatic), `Thickness` |
| `Triangle` | `PointA`, `PointB`, `PointC` (Vector2), `Filled`, `Thickness` |
| `Text` | `Position` (Vector2), `Text`, `Size` **or** `FontSize` (pixels, clamped 6…72, default 13), `Center` (bool), `Outline` (bool) |

```textobject:Remove()     -- stops drawing it; Destroy() is an alias
object.TextBounds   -- Vector2, Text objects only, requires an active frame
```

Notes:

- Objects are collected and drawn once per frame by the compatibility layer, sorted
  by `ZIndex`. Removed objects are dropped from the list on the next frame.
- `Transparency` is used directly as the alpha channel, so `1` means fully opaque —
  the opposite of what the name suggests.
- `Color` components are clamped to 0…1 and scaled to 0…255.
- `Drawing.Fonts` exists (`UI=0`, `System=1`, `Plex=2`, `Monospace=3`) but the
  values are **placeholders**: font selection is not implemented and the overlay's
  current font is always used.
- `TextBounds` measures with ImGui and needs an active frame; only call it from a
  frame callback or a task that runs during one.
- For `Text`, `Size` is a **number**, not a Vector2 — this differs from the usual
  Drawing-library shape. `FontSize` is preferred and falls back to `Size`.

Object helpers:

```lua
isrenderobj(object)                     --> boolean (false once Removed)
getrenderproperty(object, name)         --> value
setrenderproperty(object, name, value)
cleardrawcache()                        --> removes every Drawing object
```

These operate on this local implementation, not on engine objects.

### 6.2 The low-level `drawing` table

Immediate-mode drawing into the overlay's foreground draw list. Coordinates are
pixels; colours are 0–255 per channel. Call these from a frame callback — they draw
for the current frame only.

```textdrawing.Line(x1, y1, x2, y2, r, g, b, a?, thickness?)
drawing.Rect(minX, minY, maxX, maxY, r, g, b, a?, thickness?, corner?)
drawing.FilledRect(minX, minY, maxX, maxY, r, g, b, a?, corner?)
drawing.Triangle(ax, ay, bx, by, cx, cy, r, g, b, a?, filled?, thickness?)
drawing.Text(x, y, text, r, g, b, a?, size?, center?, outline?)
drawing.TextBounds(text, size?)          --> width, height
drawing.Circle(cx, cy, radius, r, g, b, a?, segments?, thickness?)
drawing.FilledCircle(cx, cy, radius, r, g, b, a?, segments?)
```

Defaults: `a = 255`, `thickness = 1`, `corner = 0`, `filled = false`,
`center = false`, `outline = false`, `segments = 0` (automatic), `size` = the
overlay's current font size clamped to 6…72. `Text` with `center` shifts x left by
half the measured width; `outline` draws four black copies offset by one pixel.

### 6.3 The `imgui` subset

Available during an active overlay frame — call these from `on_frame`.

```textimgui.Begin(name, flags?)     --> boolean (false when collapsed; still call End)
imgui.End()
imgui.Text(text)
imgui.Button(label)           --> boolean pressed
imgui.SameLine(offset?, spacing?)
imgui.Checkbox(label, value)  --> changed, new_value
imgui.SliderFloat(label, value, min, max, format?)  --> changed, new_value
```

`flags` is a raw `ImGuiWindowFlags` integer, `spacing` defaults to `-1`, `format`
to `'%.3f'`. Always pair `Begin` with `End`, including when `Begin` returns false.
This is a small subset — no InputText, ComboBox, ColorEdit, Tables or Tabs.

---

## 7. Limits and budgets

| Limit | Value | Where |
| --- | --- | --- |
| Execution budget | none: a script that never yields hangs the overlay until restart | §2.4 |
| Output panel buffer | 64 KiB (oldest dropped) | §3.2 |
| Editor script open size | 1 MB | §1.2 |
| Script filename length | 120 characters | §1.2 |
| File read/write/append size | 8 MiB | §3.6 |
| Directory listing entries | 4096 | §3.6 |
| JSON input / output / budget | 1 MiB each | §3.8 |
| JSON nesting depth | 64 | §3.8 |
| Base64 encode input | 8 MiB | §3.9 |
| Base64 decode input | 11,184,812 bytes, multiple of 4 | §3.9 |
| HTTP concurrent workers | 8 | §3.7 |
| HTTP outstanding requests | 64 | §3.7 |
| HTTP URL length | 8192 bytes | §3.7 |
| HTTP request body | 2 MiB | §3.7 |
| HTTP response body | 16 MiB, per hop | §3.7 |
| HTTP redirects followed | 5 hops | §3.7 |
| HTTP headers / cookies total | 32 KiB | §3.7 |
| HTTP connect/send/receive timeout | 10 s each (not a total) | §3.7 |
| Message-box text / caption | 4096 / 512 bytes | §3.12 |
| Concurrent message boxes | 4 | §3.12 |
| Clipboard text | 1 MiB, no NUL bytes | §3.11 |
| Virtual-key range | 1–255 | §3.11 |
| FPS cap range | 0, or 1–1000 | §3.13 |
| `table.create` size | 0 … 1,000,000 | §3.14 |
| Instance children | 100,000 per node, else empty | §5.2 |
| Instance descendants | 100,000 nodes total | §5.2 |
| `GetFullName` / `IsDescendantOf` depth | 128 ancestors | §5.2 |
| Text drawing size | 6–72 px | §6.1, §6.2 |
| Legacy routine table | 50 (unreachable — `create` is disabled) | §2.7 |

---

## 8. Errors and troubleshooting

Errors are raised as normal Lua errors, so `pcall`/`xpcall` catch them. Messages
from the C modules are prefixed with their subsystem (`filesystem: …`,
`JSON encode: …`, `messagebox: …`).

### 8.1 Output prefixes

| Prefix | Meaning |
| --- | --- |
| `[ERROR]` | The script did not compile; the compiler message follows. Nothing ran. |
| `[task] <msg>` | A scheduled task raised. That task is gone; others keep running. |
| `[frame] <msg>` | An `on_frame` callback raised. It stays registered. |
| `[signal] <msg>` | A signal listener raised. Other listeners still ran. |
| `[compat] <msg>` | The compatibility bootstrap itself failed. Most APIs will be missing — report this. |

### 8.2 Messages you are most likely to hit

| Message | Cause | Fix |
| --- | --- | --- |
| `task.wait requires a task coroutine` | `task.wait` outside a task, e.g. in `on_frame` | `task.spawn(function() … end)` |
| `request requires a task.spawn coroutine` | HTTP from a non-yieldable context | Same |
| `messagebox requires a task coroutine` | `messagebox` outside a task | Same |
| `signal:Wait requires a task coroutine` | `:Wait()` outside a task | Same |
| `cannot cancel the running task` | `task.cancel(coroutine.running())` | Cancel from another task |
| `task is not scheduled or already finished` | `task.cancel` on a dead/foreign thread | Keep the thread `task.spawn` returned |
| `routine.create is unavailable; use on_frame instead` | Legacy routine API | Use `on_frame` or `task.spawn` |
| `function has no _ENV upvalue` | `setfenv` on a C function or a closure without `_ENV` | Only Lua functions have an environment |
| `table expected` | `setreadonly` on something that is not a table | Read-only applies to tables |
| `filesystem: absolute paths are not permitted` | `C:\…` or `/…` passed to a file helper | Use a workspace-relative path |
| `filesystem: path traversal is not permitted` | `..` in the path | Stay inside the workspace |
| `filesystem: symbolic links are not permitted` | A link anywhere along the path | Use a real file or folder |
| `filesystem: file not found` / `folder not found` | Missing target | Check with `isfile`/`isfolder` first |
| `filesystem: operation on workspace root is not permitted` | `delfile('')`, `readfile('.')` and similar | Name an actual entry |
| `Url must be an HTTP or HTTPS URL under 8192 bytes` | Bad scheme, over-long or NUL-containing URL | Use `http://` or `https://` |
| `too many HTTP requests` | More than 8 in flight or 64 outstanding | Reuse results; do not fire per frame |
| `too many HTTP redirects` | More than 5 hops | Check the URL; a loop is a server-side problem |
| `redirect to a non-HTTP location` | `Location` had another scheme, a CR/LF or a NUL | Do not follow it; fetch the final URL directly |
| `response body too large` | A hop returned more than 16 MiB | Fetch something smaller |
| `attempt to modify a readonly table` | Writing a new key to a table `setreadonly` locked | `setreadonly(t, false)` first |
| `HTTP GET failed: 404 Not Found` | `game:HttpGet` on a non-2xx status | Use `request` and inspect `StatusCode` |
| `JSON encode: cyclic JSON table` | A table that references itself | Break the cycle |
| `JSON encode: sparse JSON arrays are unsupported` | Holes in the sequence part | Fill or re-index |
| `JSON encode: unsupported JSON value` / `unsupported userdata in JSON` | Function, thread or non-`json.null` userdata | Convert to a string or number first |
| `invalid base64 length` / `data` / `padding` | Non-canonical or whitespace-containing input | Strip whitespace; use padded base64 |
| `FPS must be 0 or between 1 and 1000` | Out-of-range or non-finite cap | Clamp it |
| `FPS cap unavailable: scheduler write failed or offset is invalid` | The scheduler offsets are not usable right now | Treat as unavailable; do not retry in a loop |
| `invalid messagebox arguments` | Oversized text/caption, negative flags or a NUL byte | Shrink the strings |
| `too many message boxes` | More than four dialogs open | Close some |
| `virtual key must be 1-255` | Key code out of range | Use a valid virtual-key code |
| `Property Size is not writable for Camera` | Unsupported write target | Only the four writable cases in §5.4 |
| `Could not write CFrame` | The memory write was rejected or the offsets are unavailable | Check the connection; do not retry every frame |
| `Size must be positive` | A zero or negative component | Use positive values |
| `unsupported drawing type: Rect` | Wrong kind name | `Square`, not `Rect` |
| `drawing object expected` | A render helper got something that is not a live `Drawing.new` object | Keep the object; do not recreate it every frame |
| `expected six hex digits` | `Color3.fromHex('#fff')` | Use `#rrggbb` |
| `CFrame multiplication supports Vector3 only` | `cf * cf` or `cf * number` | Transform a Vector3 |
| `size must be an integer between 0 and 1000000` | `table.create` argument | Clamp it |
| `cannot clone a protected metatable` | `table.clone` on a table with `__metatable` | Clone the contents yourself |
| `attempt to index a nil value (global 'game')` | The VM was created before Moonlight attached | Attach first, then run; see §2.1 |

### 8.3 Silent problems (no error at all)

- A synthetic input call returns `false` because Roblox does not own the foreground.
- An unimplemented Instance property returns `nil`, exactly like a missing child.
- `GetDescendants()` quietly truncates at 100,000 nodes, and `GetChildren()` quietly
  returns nothing at all when a node's child span fails its plausibility check.
- A stale Instance still reads, but from freed or reused memory.
- `setfpscap` can succeed and still be ignored by the client.
- An abandoned HTTP request keeps its worker slot until WinINet returns.

---

## 9. What is not implemented

By design, because an external process cannot provide them:

- **In-client VM inspection**: `getgc`, `getinstances`, `getnilinstances`,
  `getscripts`, `getloadedmodules`, `getconnections`, `gethui`, `getrenv`,
  `getcallingscript`, `getthreadidentity`, `setthreadidentity`.
- **Hooking**: `hookfunction`, `hookmetamethod`, `getnamecallmethod`,
  `setnamecallmethod`. Replacing a function body or intercepting `__namecall` needs
  the engine's own VM.
- **Engine interaction**: `firetouchinterest`, `fireclickdetector`, `firesignal`,
  `isnetworkowner`, real signals, real `Instance.new`, remotes, `Destroy`,
  attributes, hidden properties, raycasts.
- **Networking**: `WebSocket` / `WebSocket.connect`.
- **Crypto**: `crypt.encrypt`, `crypt.decrypt`, `crypt.hash`. A local cipher that
  differed from the documented one would silently corrupt scripts that round-trip
  data with another executor, so these are absent rather than approximated. Base64
  is documented as encoding, not encryption.
- **Other**: `gethwid`, image/`Drawing` textures, real font selection, Luau syntax
  and type checking, a full `Enum`, and any guarantee that an approximation matches
  the engine's behaviour.

`checkcaller`, `isexecutorclosure`, `cloneref` and `newcclosure` **are** implemented,
but they answer for this VM rather than for Roblox's — see [§3.4](#34-environments).
They satisfy the shape of the API, not the engine semantics behind it.

`getreg()` returns the **local Lua registry**, not Roblox's. `io`, `os`, `package`
and `debug` are standard Lua and are powerful, but they are not UNC-compatible
replacements for the missing APIs. See the [sUNC documentation](https://docs.sunc.io/)
for the full surface this partial layer does not claim to implement.

Portable tests cannot validate Windows rendering, live networking or live Roblox
behaviour; those paths remain unverified.

---

## 10. Examples

### 10.1 The loop that does not freeze the overlay

<!-- docs-example: run -->
```lua
-- WRONG: never yields, stopped by the deadline after 5 seconds
-- while true do end

-- RIGHT: yields every iteration
task.spawn(function()
    while true do
        print('tick', tick())
        task.wait(1)
    end
end)
```

### 10.2 Player boxes with `WorldToScreen`

```lua
local players = game:GetService('Players')
local HALF_HEIGHT = 2.9      -- studs above/below the root part to project

on_frame(function()
    local localPlayer = players.LocalPlayer
    if not localPlayer then return end

    for _, player in ipairs(players:GetPlayers()) do
        if player ~= localPlayer then
            local character = player.Character
            local root = character and character:FindFirstChild('HumanoidRootPart')
            local position = root and root.Position
            if position then
                -- Project two points and let the distance between them be the box
                -- height, so the box scales with distance for free.
                local top, topOn = WorldToScreen(position + Vector3.new(0, HALF_HEIGHT, 0))
                local bottom, bottomOn = WorldToScreen(position - Vector3.new(0, HALF_HEIGHT, 0))
                if topOn and bottomOn and bottom.Y > top.Y then
                    local height = bottom.Y - top.Y
                    local width = height * 0.5
                    local left = top.X - width * 0.5
                    drawing.Rect(left, top.Y, left + width, bottom.Y, 255, 105, 180, 255, 1.5)
                    local label = player.DisplayName
                    if not label or label == '' then label = player.Name end
                    drawing.Text(top.X, top.Y - 15, label, 255, 255, 255, 255, 13, true, true)
                end
            end
        end
    end
end)
```

### 10.3 A `Drawing.new` object you keep and update

<!-- docs-example: run -->
```lua
-- Create the object ONCE. Recreating it every frame leaks objects and re-sorts
-- the draw list for nothing.
local box = Drawing.new('Square')
box.Thickness = 2
box.Color = Color3.fromHex('#ff69b4')
box.Visible = false

local show = true
on_frame(function()
    box.Visible = show
    if not show then return end
    local w, h = get_screen_size()
    box.Position = Vector2.new(w * 0.5 - 40, h * 0.5 - 40)
    box.Size = Vector2.new(80, 80)
end)

-- Toggle it every five seconds, then clean up for good after three toggles.
task.spawn(function()
    for _ = 1, 3 do
        task.wait(5)
        show = not show
    end
    box:Remove()          -- permanent: isrenderobj(box) is false afterwards
    print('done, box removed')
end)
```

### 10.4 HTTP plus JSON, with real error handling

```lua
task.spawn(function()
    local ok, result = pcall(request, {
        Url = 'https://api.example.com/status',
        Method = 'GET',
        Headers = { ['Accept'] = 'application/json' },
    })

    if not ok then
        warn('network error: ' .. tostring(result))
        return
    end
    if not result.Success then
        warn('status ' .. result.StatusCode .. ' ' .. result.StatusMessage)
        return
    end

    local decoded = json.decode(result.Body)
    for _, entry in ipairs(decoded.servers or {}) do
        -- JSON null arrives as json.null, not nil, so test for it explicitly.
        local online = entry.online
        if online == nil or online == json.null then online = 'unknown' end
        print(entry.name, entry.players, online)
    end
end)
```

### 10.5 A settings file round trip

<!-- docs-example: run -->
```lua
local path = 'myscript/settings.json'

local function load()
    if not isfile(path) then return { boxes = true, colour = '#ff69b4' } end
    local ok, decoded = pcall(json.decode, readfile(path))
    return ok and decoded or { boxes = true, colour = '#ff69b4' }
end

local function save(settings)
    makefolder('myscript')                 -- creates parents, no error if it exists
    writefile(path, json.encode(settings))
end

local settings = load()
print('boxes are ' .. tostring(settings.boxes))
settings.boxes = false
save(settings)
```

### 10.6 Input automation that always releases

```lua
if not isrbxactive() then
    warn('roblox is not in the foreground; input will not be sent')
    return
end

local VK_SPACE = 0x20
keypress(VK_SPACE)
task.wait(0.12)
keyrelease(VK_SPACE)          -- never leave a key held

for _ = 1, 3 do
    mouse1click()             -- down and up in one call
    task.wait(0.05)
end
```

### 10.7 A script-drawn ImGui window

```lua
local value, checked = 0.5, false

on_frame(function()
    if imgui.Begin('My script window') then
        imgui.Text('hello from lua ' .. _VERSION)
        local changed, next = imgui.SliderFloat('Amount', value, 0, 1)
        if changed then value = next end
        local toggled, now = imgui.Checkbox('Enabled', checked)
        if toggled then checked = now end
        imgui.SameLine()
        if imgui.Button('Print it') then print(value, checked) end
    end
    imgui.End()               -- always, even when Begin returned false
end)
```

### 10.8 Listening for input

```lua
local uis = game:GetService('UserInputService')

uis.InputBegan:Connect(function(input, gameProcessed)
    if input.KeyCode == 0x47 then                 -- 'G'
        print('g pressed')
    elseif input.UserInputType == Enum.UserInputType.MouseButton1 then
        print('left click at', get_mouse_position())
    end
end)

task.spawn(function()
    local dt = uis.Heartbeat:Wait()
    print('waited one frame, dt = ' .. dt)
end)
```

### 10.9 Loading a remote script

The usual one-liner is `loadstring(game:HttpGet(url))()`. It works, but it throws
away both error messages: `loadstring` returns `nil` plus a compile message when the
chunk is not valid Lua, and calling that `nil` reports only *attempt to call a nil
value*. This form keeps both, and costs nothing:

```lua
local url = 'https://example.com/loader.lua'

local chunk, message = loadstring(game:HttpGet(url), url)
if not chunk then
    warn('the downloaded script does not compile: ' .. tostring(message))
    return
end

local ok, runtime = pcall(chunk)
if not ok then warn('the downloaded script raised: ' .. tostring(runtime)) end
```

Two things to know before running a large remote loader:

- It runs in one frame slice, so the **script deadline** applies to the whole thing
  ([§2.4](#24-the-execution-deadline)). A multi-megabyte or obfuscated chunk can
  need far more than the default 5 seconds; raise the slider in the Scripts panel
  first, and expect the overlay not to respond while it runs.
- Redirects are followed and responses up to 16 MiB are accepted, so a short URL or
  a CDN hop is not a problem. A loader that chains into another `loadstring` is just
  more code running with your permissions.

Treat a fetched script exactly like one you pasted in yourself: it runs unsandboxed,
with `io`, `os` and `debug` available, and an obfuscated payload cannot be reviewed.

---

## Appendix A: every global, alphabetically

Standard Lua 5.4 globals are omitted except where Moonlight replaces or extends
them. Section references point at the documentation above.

| Global | Kind | § |
| --- | --- | --- |
| `base64.decode` / `base64.encode` | function | 3.9 |
| `base64decode` / `base64encode` | function | 3.9 |
| `base64_decode` / `base64_encode` | function (alias) | 3.9 |
| `bit32.arshift` … `bit32.countrz` | table of 15 functions | 3.10 |
| `CFrame` | type | 4.3 |
| `checkcaller` | function | 3.4 |
| `clear_output` | function | 3.2 |
| `cloneref` | function | 3.4 |
| `clonefunction` | function | 3.4 |
| `Color3` | type | 4.2 |
| `crypt.base64*` | table (Base64 aliases only) | 3.9 |
| `debug.getupvalues` | function (added to the standard `debug`) | 3.4 |
| `delay` | function (alias of `task.delay`) | 2.3 |
| `delfile` / `delfolder` | function | 3.6 |
| `Drawing` / `Drawing.new` / `Drawing.Fonts` | type | 6.1 |
| `drawing.Line` … `drawing.FilledCircle` | table of 8 functions | 6.2 |
| `Enum` | table (3 entries) | 4.4 |
| `errorl` | function (print alias) | 3.2 |
| `execute` | function | 3.3 |
| `appendfile` | function | 3.6 |
| `game` | Instance | 5 |
| `getclipboard` | function | 3.11 |
| `getcustomasset` / `getsynasset` | function | 3.6 |
| `getexecutorname` | function | 3.1 |
| `getfenv` | function | 3.4 |
| `getfpscap` | function | 3.13 |
| `getgenv` | function | 3.4 |
| `get_mouse_position` | function | 3.11 |
| `get_screen_size` | function | 3.11 |
| `getrawmetatable` | function | 3.4 |
| `getreg` | function | 3.4 |
| `getrenderproperty` | function | 6.1 |
| `identifyexecutor` | function | 3.1 |
| `imgui.Begin` … `imgui.SliderFloat` | table of 7 functions | 6.3 |
| `iscclosure` / `islclosure` | function | 3.4 |
| `isexecutorclosure` | function (same test as `iscclosure`) | 3.4 |
| `isreadonly` | function | 3.4 |
| `isfile` / `isfolder` | function | 3.6 |
| `isgameactive` / `isrbxactive` | function | 3.11 |
| `iskeypressed` | function | 3.11 |
| `ismouse1pressed` / `ismouse2pressed` | function | 3.11 |
| `isrenderobj` | function | 6.1 |
| `iswindowactive` | function | 3.11 |
| `json.decode` / `json.encode` / `json.null` | table | 3.8 |
| `keyclick` / `keypress` / `keyrelease` / `keytap` | function | 3.11 |
| `listfiles` | function | 3.6 |
| `loadstring` | function (Luau/5.1-style addition over `load`) | 3.3 |
| `makefolder` | function | 3.6 |
| `math.clamp` / `math.round` / `math.sign` | function (added to `math`) | 3.14 |
| `messagebox` | function | 3.12 |
| `mouse1click` / `mouse1press` / `mouse1release` | function | 3.11 |
| `newcclosure` | function | 3.4 |
| `mouse2click` / `mouse2press` / `mouse2release` | function | 3.11 |
| `mousemoveabs` / `mousemoverel` / `mousescroll` | function | 3.11 |
| `on_frame` / `remove_frame` | function | 2.2 |
| `print` | function (replaces the standard one) | 3.2 |
| `printl` | function (alias) | 3.2 |
| `queue_on_teleport` | function | 2.3 |
| `readfile` / `writefile` | function | 3.6 |
| `request` / `http_request` / `http.request` / `syn.request` | function | 3.7 |
| `routine.*` | table (legacy, `create` disabled) | 2.7 |
| `setclipboard` / `setrbxclipboard` / `toclipboard` | function | 3.11 |
| `setfenv` | function | 3.4 |
| `setfpscap` | function | 3.13 |
| `setrawmetatable` | function | 3.4 |
| `setreadonly` | function | 3.4 |
| `setrenderproperty` / `cleardrawcache` | function | 6.1 |
| `spawn` | function (alias of `task.spawn`) | 2.3 |
| `string.split` | function (added to `string`) | 3.14 |
| `table.clear` / `table.clone` / `table.create` / `table.find` | function (added to `table`) | 3.14 |
| `task.cancel` / `task.defer` / `task.delay` / `task.spawn` / `task.wait` | table | 2.3 |
| `tick` | function (monotonic) | 3.11 |
| `touserdata` | function | 3.4 |
| `typeof` | function (Luau-style addition) | 4.5 |
| `unpack` | function (alias of `table.unpack`) | 3.14 |
| `Vector2` / `Vector3` | type | 4.1 |
| `wait` | function (alias of `task.wait`) | 2.3 |
| `warn` | function (print alias) | 3.2 |
| `workspace` | Instance | 5 |
| `WorldToScreen` | function | 3.15 |

Internal names a script can see but should not call: `__moon_is_instance`,
`__moon_input`, `__moon_http_start`, `__moon_http_poll`, `__moon_http_get`,
`__moon_http_service`, `__moon_messagebox_start`, `__moon_messagebox_poll`,
`__moon_mouse`, `__moon_runservice`, `__moon_uis`, `__moon_v2_mt`, `__moon_v3_mt`.
They are how the compatibility layer is wired together and can change at any time.

---

## Appendix B: sUNC coverage audit

`tests/portable/unc_audit.lua` probes this VM for the sUNC surface and reports
presence, type and behaviour per category. Reproduce it with
`./tests/portable/run_lua_link.sh`; the numbers below are that run's output, and the
audit **fails if a pinned entry changes**, so support cannot quietly disappear and
absent APIs cannot be reported as present.

| Category | Present | Absent |
| --- | --- | --- |
| identification | 2/2 | – |
| environment | 15/28 | getrenv, hookfunction, hookmetamethod, getnamecallmethod, setnamecallmethod, getcallingscript, getscripts, getloadedmodules, getgc, getinstances, getnilinstances, getconnections, gethui |
| scheduling | 9/9 | – |
| filesystem | 12/12 | – |
| http | 4/6 | WebSocket, WebSocket.connect |
| input | 15/15 | – |
| drawing | 9/9 | – |
| types | 8/8 | – |
| crypt | 6/9 | crypt.encrypt, crypt.decrypt, crypt.hash |
| bit32 | 15/15 | – |
| engine-interaction | 3/9 | firetouchinterest, fireclickdetector, firesignal, isnetworkowner, getthreadidentity, setthreadidentity |
| **Total** | **98/122** | 24 absent, 0 present with the wrong type |

Behavioural probes (all 12 passing) cover `loadstring` error reporting,
`identifyexecutor`, the Base64 round trip, the filesystem round trip,
`getcustomasset`/`getsynasset`, the `delay` alias, `typeof` on compatibility types,
`task.wait` inside a scheduled task, `setreadonly` blocking a new key and clearing
again, `newcclosure` forwarding arguments and reporting as a C closure, `cloneref`
returning a usable reference, and `checkcaller` returning a boolean. The
`queue_on_teleport` audit entry uses a shape-only stand-in because the portable Lua
harness has no session monitor; its context-epoch and capacity policy is tested
separately by `tests/portable/queue_on_teleport_policy_test.cxx`, while core session
identity is covered by `tests/portable/session_context_test.cxx`. Stability timing
and a live Windows teleport are not verified here.

The absent entries are absent by design — see [§9](#9-what-is-not-implemented) for
the reason per group.

The audit runs against the manager's real environment (`execute`, `loadstring`,
`getgenv`, `getfenv`, `setfenv`, `touserdata`, `routine`) plus the module installs.
The UI-side globals a script also sees — `drawing`, `WorldToScreen`,
`get_screen_size`, `get_mouse_position`, `iskeypressed`, `ismouse1pressed`,
`ismouse2pressed`, `tick`, `on_frame`, `queue_on_teleport`, `game`, `workspace` — are registered by the
menu's Lua handler when the overlay runs, and the harness installs stand-ins with
the same names and shapes so the audit resolves them the way a script does.

---

## Appendix C: the builtin conformance test

**Scripts → `UNC test`** opens a panel that runs a conformance suite against this VM
and shows how close the implementation is to a real executor. It ships in the product,
so you can check any build without recompiling or reading test output.

The suite is `source/lua/moonlight/unc/unc_conformance.hxx`, driven by the
menu-side panel in `source/cheat/menu/panels/scripts/unc_panel.hxx`. The same source is
compiled by `tests/portable/unc_conformance_test.cxx`, so what you see in the menu is
what CI asserts; the portable numbers below are that test's output.

### C.1 What each case does

Every case is a small real script that exercises one sUNC entry the way a script would
use it — `writefile` then `readfile`, `task.spawn` then `task.wait`, a `request` that
must be refused outside a task — and reports pass or fail through a callback. Cases are
run in slices inside the scheduler's deadline, so the panel never freezes the overlay;
the slice budget is the `cases per frame` slider.

Results are one of:

| Result | Meaning |
| --- | --- |
| pass | the entry exists and behaved as the spec entry says |
| fail | the entry exists but did something else — this is the only outcome worth fixing |
| absent | the entry is not implemented; reported honestly, never as a failure |
| skipped | the case needs a facility the panel does not install (network transport) |
| timeout / pending | the case did not report in time — a scheduler bug, not a script bug |

A negative control runs too: one case is written to fail on purpose
(*base64 round trips under every alias*, asserting a wrong expectation). If it ever
passes, the suite is not actually running and the whole report is refused. That is what
keeps the panel from being able to say "100%" about a VM that ran nothing.

### C.2 The score

Two numbers are reported, and they answer different questions:

- **coverage** — passes over *every* case, including the ones that are absent. This is
  "how much of sUNC does this implement".
- **correctness** — passes over the cases that could actually run. This is "of what it
  implements, how much is right".

Current numbers (76 cases, 26 slices of 3):

| Category | Pass | Note |
| --- | --- | --- |
| identification | 2/2 | – |
| environment | 15/15 | – |
| scheduling | 9/9 | – |
| filesystem | 7/7 | – |
| http | 5/6 | one skipped: no transport installed |
| input | 5/5 | – |
| drawing | 4/4 | – |
| types | 5/5 | – |
| crypt | 2/2 | – |
| bit32 | 3/3 | – |
| engine-interaction | 3/3 | – |
| gap | 0/15 | all 15 correctly **absent** |
| **Total** | **60/76 pass** | 0 fail, 15 absent, 1 skipped, 0 timeout, 0 pending |

**Score: 80% of every case, 100% of the cases that could run.**

The 15 absent entries are `hookfunction`, `hookmetamethod`, `getnamecallmethod`,
`getgc`, `getinstances`, `getconnections`, `gethui`, `getrenv`, `getcallingscript`,
thread identity, `firetouchinterest`, `firesignal`, `isnetworkowner`, `crypt.hash`
and `WebSocket.connect`. These remain absent because they require unsupported
in-client hooks, engine facilities, or integrations; see [§9](#9-what-is-not-implemented).
The queue-on-teleport case now checks that the session-bound API is callable. The
portable runner supplies a shape-only stand-in, while context-identity/capacity
behavior has separate policy tests; stability timing and live teleport execution
have not been verified. Unsupported entries remain
listed as absent rather than dropped so the coverage number stays honest: a suite that
only tests what it can pass would report 100% and mean nothing.

### C.3 Difference from Appendix B

Appendix B asks "does this name exist and is it the right type" across all 122 audited
sUNC entries. Appendix C asks "does it *behave* correctly" across a smaller set of
entries, by running real scripts. B catches a renamed or removed API; C catches one
that exists and lies. Both run in CI, and both are pinned, so neither can quietly
regress.
