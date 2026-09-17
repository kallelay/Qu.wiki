# Roadmap

Current as of the versions below. This page changes faster than a
release does — treat a version's own `CHANGELOG.md` entry, once it
exists, as the record of what actually shipped; this page is intent,
not history.

## Shipped

**0.2.1** — file operations (`remove_file`/`rename_file`/`move_file`/
`copy_file`/`create_file`, recycle-bin support), Qu Studio's Design /
Code / Run redesign, a native GUI-runner window, a whole-app UX/design
pass.

## In progress

**0.3.0 — DSP and numerics.** Turned out much of this was already
built (filter design/analysis/application, dense linear algebra —
`eig`/`svd`/`qr`/`lu`/`det`/`rank` — `conv`/`xcorr`/`hilbert`/
`find_peaks` were all real before this version's own work started).
What actually landed for 0.3.0: `csd` (cross-spectral density),
scipy-shaped keyword arguments on `find_peaks`, `db`/`db_power`
conversions, `spectral_coherence` (kept separate from the pre-existing
`coherence` rather than overloaded by argument count — two different
things, two different names), and a genuinely new language feature,
user-defined units (`unit ppm = 1e-6`). Also folds in the
signal-processing direction from the toolkit-signal design doc.

## Planned, not yet started

**0.4.0 — Embedded systems and process/threading.** Cross-compilation
of *Qu programs themselves* to other targets (not the engine binary,
which already gets built per-platform in CI) is the open half of this —
`qu build`'s current implementation copies its own running binary, so
it's current-platform-only by construction; the bundled-import format
is already platform-independent, so this is a target-selection
problem, not a format migration. No FPGA target, explicitly. Alongside
it: a process/threading model in the shape of `System.Diagnostics
.Process`/`System.Threading` — scoped against what Qu already has
(`pmap`, worker pools, channels/mutex/semaphore), not a blank slate.

**0.5.0 — Multi-cluster compute and the full ML platform.** The
compute side builds on an existing worker-queue/pool system
(`queue()`/`pool ... end pool`/`run <queue> on any`) rather than
starting cold — extending it to automatic GPU/CPU balancing and
cross-machine pools (opt-in, shared-secret trust model). The ML side
is the large end-to-end vision — dataset lifecycle, training,
explainability, uncertainty, deployment, and (the largest, newest
piece) agentic/automated-research tooling — genuinely big enough that
it may end up splitting across more than one version once someone
scopes it properly.

**Beyond 0.5.0 — file/image/signal API unification, and parallel
correctness.** A unifying `File`/`Image`/`Signal` object model
(`file.text.lines()`-style calls) is blocked on one real
language-architecture question: does that need genuine method dispatch
in Qu, or does it desugar to today's flat functions? That decision
gates the whole item, so it's not scheduled until it's made. Separately:
deterministic reduction order under `parallel for`, splittable
counter-based RNG streams, and a control-systems toolbox (`tf`/`ss`/
`bode`/etc.) — the last one pending confirmation it's in scope at all,
since the existing `impulse`/`nyquist` builtins already use those exact
names for something else (signal generation / EIS plotting).
