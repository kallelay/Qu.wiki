# Qu

Welcome. This wiki is for orientation, FAQs, and things that change more
often than a versioned spec should — the [`book/`](../tree/main/book) in
the repo itself is the authoritative reference; this is the front door.

## Start here

- **New to Qu?** → [Coming from MATLAB](Coming-from-MATLAB) or read the
  [README](../blob/main/README.md) for a 30-second feel of the language.
- **Building from source?** → [Building from Source](Building-from-Source)
- **Wondering where the project is headed?** → [Roadmap](Roadmap)
- **Something not working as expected?** → [FAQ](FAQ), then
  [open an issue](../issues/new/choose) if it's not answered there.

## What Qu actually is

A small interpreted language, MATLAB-shaped syntax, built for the
specific loop of measurement science: acquire or simulate a signal,
process it, and put a publication-quality figure in front of a claim —
without a hand-transcription step between the number and the manuscript.

The [book](../tree/main/book/src/SUMMARY.md) is the guided tour. The
[normative spec](../blob/main/docs/qu-language-spec.built.md) is built
directly from the working engine, so it can't describe a feature that
doesn't exist.

## Contributing

Issues and pull requests are welcome — see the templates that show up
automatically when you open one. `CONTRIBUTING.md` doesn't exist yet as
a separate doc; for now, the [PR checklist](../blob/main/.github/PULL_REQUEST_TEMPLATE.md)
covers what a change needs before it's mergeable (tests passing, new
behaviour actually tested, not just manually checked).
