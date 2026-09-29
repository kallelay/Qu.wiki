# FAQ

**Is Qu ready to replace my MATLAB/Python workflow today?**

Depends what for. The numerical core is checked against reference
implementations (NumPy/SciPy/MATLAB) and the test suite runs to more
than 3,000 cases, so the answer for "does `fft`/`svd`/`butter` give the
right number" is a solid yes. The honest caveat is 0.x maturity: one
implementation, a small number of users so far, and a specification
that's occasionally ahead of what's built. It's being used for real
work; it hasn't yet been used for *your* real work.

**Why a new language instead of a Python/NumPy library?**

The pitch isn't "faster NumPy" — it's collapsing the usual three-language
pipeline (compute in one tool, plot in another, hand-copy numbers into
the manuscript) into one, so there's no transcription step between a
computed number and a claim in a paper. That only works if the language
itself, not a library bolted onto a general-purpose one, owns both
halves.

**Does Qu run on \[my platform\]?**

Windows (x86_64, arm64), Linux (x86_64, arm64, plus a static musl build)
and macOS (arm64 only; there is no Intel Mac build), via the binaries on
the [Releases page](../releases). Anything else, build from source: see
[Building from Source](Building-from-Source). iOS and Android aren't covered, and the reasoning is
written directly into
[`.github/workflows/release.yml`](../blob/main/.github/workflows/release.yml) —
iOS has no way to ship an interpreter as a normal app; Android's
realistic route is a WASM build, tracked but not solved (`qu-wasm`
today wraps only the numeric core).

**Can I run a script and then poke at its variables?**

Yes: `qu repl script.qu` runs the file, then leaves you at a prompt with
its variables and functions still defined (like `python -i`). If the
script errors, it prints the error and exits with status 1 instead of
giving you a prompt. Details and the REPL commands are on
[Running Qu](Running-Qu).

**Is there a package manager / can I install libraries?**

Not yet, beyond the built-in `import` mechanism for local `.qu` files
(which bundles the transitive import graph into a built binary, so a
built artifact doesn't break when moved off the machine it was built
on). A registry/package system isn't in the current roadmap.

**A function gave me an error instead of a number I expected — is that
a bug?**

Probably not, and it's worth reading the actual error text before
filing an issue. Qu's stated design commitment is that silence is the
worst failure — a shape mismatch, a non-positive-definite matrix, an
unread keyword argument, all of these are meant to error loudly rather
than guess. If the error message itself is unclear or wrong, *that's*
worth a bug report.

**Fixed: `resample_to` used to alias when downsampling (v0.3.0 and
earlier)**

Through v0.3.0, `resample_to(signal, new_fs)` was pure linear
interpolation between the old and new time grids, with no
anti-aliasing filter first — downsampling to a rate below twice your
signal's highest frequency component would silently fold that energy
back into the passband. This is fixed as of v0.4.0: `resample_to` now
applies a lowpass filter at the new Nyquist cutoff before decimating
when lowering the rate (upsampling was never affected). This changes
`resample_to`'s numeric output for downsampling calls and adds group
delay it didn't have before — a deliberate correctness fix. Native
multirate builtins also shipped alongside it:
`upsample`/`downsample`/`resample_int`, for when you want direct
control over the anti-alias filter order or a single-pass rational
rate change instead of `resample_to`'s convenience wrapper.

**How do I report a real bug?**

[Open an issue](../issues/new/choose) with the smallest `.qu` script
that reproduces it — the template asks for exactly this. If a wrong
*number* came out silently rather than an error, say so explicitly;
that's the failure class this project cares most about catching fast.
