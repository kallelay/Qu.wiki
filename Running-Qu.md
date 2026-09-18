# Running Qu

Four different things, and the names don't make the difference obvious —
here's what actually happens with each.

| | Command | State | Use it for |
|---|---|---|---|
| **One-shot run** | `qu run script.qu` | Fresh interpreter, discarded on exit | Scripts, automation, CI |
| **Run + report** | `qu diary script.qu [-o out.html]` | Fresh interpreter, discarded on exit | A shareable HTML transcript of one run — code, output, and figures inline, Jupyter-*output*-shaped, not Jupyter-*session*-shaped |
| **REPL** | `qu repl` | Persists for the whole session | Interactive exploration, building up a workspace incrementally |
| **Sandboxed** | `qu run --sandbox script.qu`, or `sandbox_mode(true)` inside a script | Same as run/REPL, plus a capability deny-list | Running untrusted or third-party `.qu` code |

## What "sandboxed" actually restricts

`sandbox_mode(true)` (or the CLI's `--sandbox` flag) turns on a checked
deny-list at the single chokepoint every builtin call passes through
before it does anything — not a per-function opt-in that's easy to miss
one of. It's real capability restriction, not a lint.

## What's genuinely missing right now

**Run a file, then keep going interactively** — Python's `python -i
script.py`, or a Jupyter notebook's "run all cells, kernel stays alive."
Today, `qu run` exits when the script ends and `qu repl` starts from
nothing; there's no way to load a script's state and keep working from
it at the command line. Worth having; not built yet.

## Qu Studio

Right now, Qu Studio's "Run" button is closer to `qu run` than `qu
repl` — clicking Run spawns a brand-new, one-shot `qu` process against
whatever the editor currently holds, every time. Nothing persists
between runs. This is being changed to a genuine REPL model (state
carries over between runs, closer to a Jupyter kernel) — check the
[Roadmap](Roadmap) for status.
