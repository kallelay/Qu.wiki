# Roadmap

Current as of v0.4.4 (2026-09-29). This page changes faster than a
release does: treat a version's own
[`CHANGELOG.md`](../blob/main/CHANGELOG.md) entry as the record of what
actually shipped. This page is intent, not history.

## Shipped

**v0.4.4** (the current release; it also carries everything in the 0.4.0
and 0.4.3 entries below)

- **Statistics.** Every family on the distribution-relationships chart
  under MATLAB's names: `*pdf`/`*cdf`/`*inv`/`*rnd`/`*stat`, and
  maximum-likelihood `*fit` for twelve of them (76 functions). Parameter
  uncertainty (standard errors, confidence intervals, p-values,
  bootstrap) on every least-squares fit. Compensated summation in
  `sum`/`mean`/`dot`.
- **Language and runtime.** Boolean masks read as 0/1 in reductions and
  arithmetic; `sleep` with time units.
- **Also in this release, without a changelog entry of their own.**
  `with <module> ... end` blocks; a second wave of PDF functions (page
  geometry and page-tree operations, bookmarks, annotations,
  attachments, metadata, text search and diff); and an image wave
  (adaptive thresholds, region measurements, gradients, colour spaces,
  morphology, watershed, drawing overlays).
- **Dependencies.** A large dependency refresh and a clean frontend
  `npm audit`.

**v0.4.3**

- **Office toolkit, first cut.** `import docx`, `import pptx` and
  in-place workbook editing in `import xlsx`, with surgical edits (only
  the parts an operation touches are rewritten). `to_pdf` through
  LibreOffice when it is installed.
- **`pdf.render`** (a PDF page to an image through PDFium),
  `load_library`/`native_call` for C functions in a shared library, LDA/
  QDA/PLS/ICA, and streaming output from `qu run`.

**v0.4.0**

- **Machine learning.** `jacobian`/`hessian`/`vmap`/`value_and_grad`,
  `circuit_fit`/`sysid` for impedance data, isolation forest, Gaussian
  processes, NMF and ARIMA.
- **Shell and process control.** Environment variables, `kill`, exec
  timeouts and monitored child processes.
- **More toolkits.** PID/sliding-mode/fuzzy controllers, advanced
  time-frequency analysis, JPEG/TIFF, SVG shapes and I/O, and a PDF
  toolkit (page count, info, merge, extract pages and text).

**v0.3.0**

- Signal-toolkit diagnostics and integrity checks, rolling statistics,
  `mem_usage()` and a region profiler, `qu repl <file.qu>` (run a script,
  keep its session), a real Jupyter kernel, and a persistent kernel
  behind Qu Studio's Run button.

## In progress

**Office toolkit, second wave.** Excel charts (XY/line/bar, with an
impedance Nyquist convenience), conditional formatting and data
validation; Word headers/footers, page setup, lists, hyperlinks and
comment creation; PowerPoint speaker-notes creation, shape editing and
theme editing. The design and the "not built yet" list are in
[`docs/design/toolkit-office.md`](../blob/main/docs/design/toolkit-office.md).

## Not scheduled

These are recorded in the design docs or the backlog, and none is
started:

- **Office:** formula evaluation and pivot tables (each is an engine in
  its own right), PowerPoint charts, animations and master editing,
  DOCX table-of-contents and cross-reference fields beyond insertion.
- **ML:** `hdbscan`/`umap`, and ONNX/quantization/export and
  explainability (`shap`/partial dependence).
- **Images:** a colour-space/bit-depth tag on `Image`, a lazy pipeline
  with GPU fusion, a vector scene-graph type, non-destructive editing.
  SVG is at its buildable ceiling until the vector type exists.
- **PDF:** forms, redaction, signatures, encryption, and vector graphics
  (which depends on the vector type above).
- **Qu Studio on Tauri 2**, which is what would clear an outstanding
  dependency security alert.
- **Ideas, not commitments:** cross-compiling Qu programs to other
  targets (`qu build` copies the running binary, so it is
  current-platform-only today) and spreading jobs across several
  machines.
