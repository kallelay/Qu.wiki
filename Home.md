# Qu

Welcome. This wiki is for orientation, FAQs, and things that change more
often than a versioned spec should — the [`book/`](../tree/main/book) in
the repo itself is the authoritative reference; this is the front door.

## Start here

- **New to Qu?** → [Coming from MATLAB](Coming-from-MATLAB) or read the
  [README](../blob/main/README.md) for a 30-second feel of the language.
- **Not sure whether to `run`, `repl`, or `diary`?** → [Running Qu](Running-Qu)
  (including `qu repl script.qu`: run a file, then keep its variables at the prompt)
- **Building from source?** → [Building from Source](Building-from-Source)
- **Wondering where the project is headed?** → [Roadmap](Roadmap)
- **Something not working as expected?** → [FAQ](FAQ), then
  [open an issue](../issues/new/choose) if it's not answered there.

## What Qu actually is

A small interpreted language for the specific loop of measurement
science: acquire or simulate a signal, process it, and put a
publication-quality figure in front of a claim — without a
hand-transcription step between the number and the manuscript.

Not a MATLAB clone, and not trying to be exactly-compatible with one
(a stated non-goal from day one) — the matrix-first computation,
plotting conventions and DSP vocabulary land somewhere between MATLAB
and Octave, while control flow and readability draw from four
languages at once (Visual Basic, FORTRAN, MATLAB, Python), each for a
specific thing: BASIC's plain-English blocks, FORTRAN's array
semantics, MATLAB's matrix literals and broadcasting, Python's
readability. Individual features have their own, more specific
lineage — `+=`/`++` and `do...until` are Octave's; `arrayfun`,
`nargin`/`varargin` and anonymous `@`-functions are MATLAB's. See the
[language spec](../blob/main/docs/qu-language-spec.built.md)'s own
design-influences section for the full breakdown.

The [book](../tree/main/book/src/SUMMARY.md) is the guided tour. The
[normative spec](../blob/main/docs/qu-language-spec.built.md) is built
directly from the working engine, so it can't describe a feature that
doesn't exist.

## Contributing

Issues and pull requests are welcome — see the templates that show up
automatically when you open one. Start with
[`CONTRIBUTING.md`](../blob/main/CONTRIBUTING.md); the
[PR checklist](../blob/main/.github/PULL_REQUEST_TEMPLATE.md) covers what
a change needs before it's mergeable (tests passing, new behaviour
actually tested, not just manually checked). Security reports go through
[`SECURITY.md`](../blob/main/SECURITY.md).
