# Coming from MATLAB

Qu isn't a MATLAB clone or aiming for compatibility with one (a stated
non-goal since version 0.1) — its matrix-first computation, plotting
conventions and DSP vocabulary sit somewhere between MATLAB and
Octave, which is close enough that most of what you already know
carries over directly. The differences below are the ones that
actually bite, not an exhaustive diff.

| | MATLAB | Qu |
|---|---|---|
| Array indexing | 1-based | **0-based**, with an opt-in 1-based compatibility mode (`module old_code(index_base=1)`) for porting existing scripts without rewriting every index |
| Matrix vs. elementwise multiply | `*` / `.*` | Same: `*` is matrix multiply, `.*` is elementwise |
| Ranges | `1:10`, `0:0.1:10` | Both spellings work, plus a compact literal form (`1:0.1:3`) |
| Complex literals | `3+4i` | `3+4i` |
| Physical units | not native | `5V`, `100ms` as real literals, not comments — `V + F` is a real error, not a silent `8` |
| Matrix storage | column-major | Column-major (same BLAS/LAPACK/Fortran convention) |
| Blocks | `end` | `end`, indentation is stylistic only (not Python-significant) |
| Broadcasting | `sin(x)` over an array | Same — elemental math throughout |
| Pipe/chaining | not native | `\|>` |
| Signal with sample-rate metadata | not a distinct type | `Signal` is a real, distinct value type — not a plain vector with the sample rate tracked separately in a variable you have to remember to pass around |
| REPL | `>>` | `qu repl`; `qu repl script.qu` runs the script first and keeps its variables, like running a script in MATLAB and then typing at the command window |
| Reproducible RNG | `rng(seed)` | `seed(n)`, splitmix64 stream |

## The two things worth actually reading about before porting real code

**Unread keyword arguments are errors, not silent no-ops.** If a
function is called with a keyword it never looks at — a typo, or a
keyword that belongs to a sibling function — Qu rejects the call. This
is checked against what the function's own code actually reads, not a
separate list someone has to remember to update, so it can't drift out
of sync with the implementation. If a MATLAB port silently drops an
option, the equivalent Qu call will error instead of running with a
default you didn't ask for.

**A function cannot rewrite its caller's variables by accident.**
Assignment inside a function is local; reads fall through to the
enclosing scope; `global` exists for when writing through is actually
what's wanted. MATLAB's own scoping is similar in spirit but the
failure modes around nested functions and `eval` are different enough
that it's worth not assuming.

See the [full language spec](../blob/main/docs/qu-language-spec.built.md)
for anything not covered here — this page is a bridge, not a reference.
