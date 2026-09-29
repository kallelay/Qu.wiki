# Running Qu

Several commands run Qu code, and the names don't make the difference
obvious. Here's what actually happens with each.

| | Command | State | Use it for |
|---|---|---|---|
| **One-shot run** | `qu run script.qu` | Fresh interpreter, discarded on exit | Scripts, automation, CI |
| **One-liner** | `qu eval "2 + 2"` | Fresh interpreter, discarded on exit | A quick check from the shell |
| **Run + report** | `qu diary script.qu [-o out.html]` | Fresh interpreter, discarded on exit | A shareable HTML transcript of one run: code, output and figures inline |
| **REPL** | `qu repl` | Persists for the whole session | Interactive exploration, building up a workspace incrementally |
| **Run, then REPL** | `qu repl script.qu` | The script's variables and functions stay alive in the session | Load your setup, then keep working with it at the prompt |
| **Sandboxed** | `qu run --sandbox script.qu`, or `sandbox_mode(true)` inside a script | Same as run/REPL, plus a capability deny-list | Running untrusted or third-party `.qu` code |

## Run a file, then keep going: `qu repl script.qu`

Give `repl` a file and it runs that file first, then hands you a prompt
in the same session, so everything the script defined is still there.
It's the same idea as Python's `python -i script.py`.

Given `setup.qu`:

```qu
x = 41
function f(a)
  return a + 1
end function
print("loaded")
```

a session looks like this:

```
> qu repl setup.qu
Qu 0.4.4 — `:help` for commands, `:quit` to leave
loaded
qu> f(x)
ans = 42
qu> :quit
```

The script's output prints first, exactly as `qu run` would print it.
Its variables and functions are then available at the prompt, so you can
inspect a result, call a helper, or re-run one step with a changed
parameter without loading the data again.

Things to know:

- **If the script fails, you don't get a prompt.** A runtime error, or a
  file that can't be read, prints the error and exits with status 1. This
  differs from `python -i`, which drops into the prompt anyway. Fix the
  script (or `qu run` it to see the error in context) and start again.
- **Top-level names are kept.** Assignments and function definitions at
  the top level of the script are available afterwards. Anything defined
  inside a function is local to it, as usual.
- **It is a normal REPL afterwards.** `:clear` drops everything the
  script defined, and `:quit` (or Ctrl+D) leaves.

### REPL commands

Lines starting with `:` are REPL commands, not Qu:

| Command | Does |
|---|---|
| `:vars`, `:whos` | List your variables, their types and a summary |
| `:clear` | Reset the session (drop all variables and functions) |
| `:cancel` | Discard a half-typed block and start over |
| `:help` | Show the command list |
| `:quit`, `:exit` | Leave (Ctrl+D also works) |

A line not ending in `;` echoes its result (`ans = ...` for a bare
expression, `name = ...` for an assignment); end it with `;` to stay
quiet. An unfinished block (`for`, `while`, `if`, `function`, `try`, or an
open bracket) keeps prompting with `...>` until it is closed.

## Output while a script runs

`qu run` and `qu eval` stream output as it is printed (line-flushed on a
terminal), so a watcher loop shows each round as it happens and output
before an error isn't lost. `flush()` pushes pending output out by hand.
`--report` keeps the old buffered behaviour; `--live` forces per-line
flushing into pipes.

## Limits and safety

- `qu run script.qu --max-time <seconds> --max-memory <MB>` are hard
  caps: the process is stopped with a message saying which limit was hit.
- `--sandbox` denies network, process and file-write builtins (and
  `load_library`/`native_call`) at call time. It is a checked deny-list at
  the one place every builtin call passes through, not a per-function
  opt-in.
- `--profile` prints per-function time and peak memory.

## Other ways in

| Command | What it is |
|---|---|
| `qu build script.qu -o out` | Produces a standalone executable that runs the script, with imports bundled |
| `qu parse script.qu [--json]` | Parse only, with structured diagnostics |
| `qu docs --json` | The builtin reference table as JSON |
| `qu kernel` | A persistent-interpreter JSON protocol on stdin/stdout, for a host program |
| `qu mcp` | A Model Context Protocol server, so an assistant can run Qu instead of guessing at it |
| `qu-jupyter install` | Registers a real Jupyter kernel, so `.ipynb` notebooks in VS Code or JupyterLab keep state across cells |

## Qu Studio

Qu Studio's Run button is backed by a persistent kernel session, so
state carries over between runs rather than starting a fresh process each
time. It is optional; everything it does is also reachable from `qu run`
and `qu repl`.
