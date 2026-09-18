# FAQ

**Is Qu ready to replace my MATLAB/Python workflow today?**

Depends what for. The numerical core is checked against reference
implementations (NumPy/SciPy/MATLAB) and the test suite runs to roughly
2,200 cases, so the answer for "does `fft`/`svd`/`butter` give the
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

Windows, Linux, and macOS, x86_64 and arm64, via the release binaries
(see [Building from Source](Building-from-Source) until those are
published). iOS and Android aren't covered, and the reasoning is
written directly into
[`.github/workflows/release.yml`](../blob/main/.github/workflows/release.yml) —
iOS has no way to ship an interpreter as a normal app; Android's
realistic route is a WASM build, tracked but not solved (`qu-wasm`
today wraps only the numeric core).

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

**Known issue: `resample_to` aliases when downsampling (as of v0.3.0)**

`resample_to(signal, new_fs)` is currently pure linear interpolation
between the old and new time grids — it does not apply an anti-aliasing
filter first. Downsampling to a rate below twice your signal's highest
frequency component will silently fold that energy back into the
passband (real aliasing, not just numerical noise), rather than
erroring or warning. Upsampling is unaffected. A fix (a lowpass filter
ahead of decimation, at the correct new-Nyquist cutoff) is planned
alongside the upcoming native multirate builtins
(`upsample`/`downsample`/`decimate`); it will change `resample_to`'s
output for downsampling calls and add group delay it doesn't currently
have — a deliberate correctness fix, not a bug in the fix itself. Until
then, if you're downsampling, apply your own lowpass filter (`butter`
+ `filtfilt`, cutoff at the new sample rate's Nyquist) before calling
`resample_to`.

**How do I report a real bug?**

[Open an issue](../issues/new/choose) with the smallest `.qu` script
that reproduces it — the template asks for exactly this. If a wrong
*number* came out silently rather than an error, say so explicitly;
that's the failure class this project cares most about catching fast.
