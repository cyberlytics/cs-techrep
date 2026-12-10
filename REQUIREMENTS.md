# Requirements — `cs-techrep`

| Field | Value |
| :--- | :--- |
| Document | `REQUIREMENTS.md` |
| Project | `CSTR_template/cs-techrep` |
| Status | Initial baseline |
| Last updated | 2026-12-10 |
| Companion document | [ARCHITECTURE.md](ARCHITECTURE.md) |

> This document describes the **problem space**: what the package must achieve and why.
> It deliberately avoids implementation choices, package dependencies, internal macros, and build mechanics.
> Those belong to [ARCHITECTURE.md](ARCHITECTURE.md).

## 1. Purpose

Technical reports in computer science and software engineering need a consistent, professional, two-column format that is familiar to readers of IEEE-style literature, but they are not conference papers. Authors also need report-specific metadata—report number, type, issuing department and institution, and a suggested citation—that conference templates do not model.

`cs-techrep` exists to make that report format repeatable and beginner-friendly. A student or researcher should be able to start from a working example, fill in a small set of metadata values, and obtain a correctly formatted technical report without assembling a preamble from scratch.

## 2. Stakeholders

| Stakeholder | Interest |
| :--- | :--- |
| Student authors | A working template that produces a professional lab or project report. |
| Researchers and supervisors | Consistent formatting across reports from the same group. |
| Issuing institution or lab | Correct report identification, branding defaults, and citation advice. |
| Readers and repositories | A stable, citable document with a clear report number and license. |
| Maintainers | A documented, maintainable class with predictable release artifacts. |
| CTAN users | An installable package with license, documentation, and examples. |

## 3. Scope

### In scope

- A document class for technical reports in computer science and software engineering.
- A two-column, IEEE-like page layout.
- A small metadata model for report identification: authors, title, affiliation, report type, report number, date, and language.
- Default values that reduce setup for the issuing institution, while remaining overridable.
- A license statement and suggested-citation block in the report.
- Bibliography support appropriate to technical reports.
- Authoring aids commonly needed in lab and project reports: code listings, tables, figures, cross-references, acronyms, units, and TODO notes.
- Example reports and a CTAN-ready distribution.

### Out of scope

- Conference or journal submission formatting for a specific publisher.
- Official IEEE conformance. The layout is IEEE-like, not an IEEE template.
- Editorial quality, scientific content, or language correctness of reports.
- Automatic assignment of report numbers; the number is supplied by the editor or issuing process.
- Toolchains other than the supported one.

## 4. Functional requirements

Priority: **M** = must, **S** = should, **C** = could.

### FR-01 — Technical-report document class (M)

The package must provide a reusable document class for technical reports.

**Acceptance criteria**

- A new report can be created by selecting the class and supplying the options used by the reference examples.
- The class produces a two-column PDF in the expected IEEE-like style.
- The class reports its own name, version, and release date in the document log.
- Text and mathematics use a scalable, Times-compatible typeface with extended glyph coverage and a matching mathematical typeface under every supported engine.

### FR-02 — Report metadata model (M)

The class must provide a single, documented place to set all report-identifying metadata.

**Acceptance criteria**

- Authors can set the author list in a form suitable for typesetting and a form suitable for the reference entry.
- Authors can set the title in a form suitable for typesetting and a form suitable for the reference entry.
- Authors can set department, institution, address, report type, report number, year, month, and language.
- The metadata appears consistently in the title block, the report notice, and the suggested citation.

### FR-03 — Usable defaults (S)

The class should supply sensible defaults so that a minimal document still compiles and identifies itself.

**Acceptance criteria**

- A document that sets no metadata still compiles.
- Default values are clearly placeholders and are easy to override.
- Defaults do not silently claim a real report number or a real author.

### FR-04 — Report identification block (M)

The first page must identify the document as a technical report of the issuing unit.

**Acceptance criteria**

- The title block shows the authors and their affiliation.
- A report notice shows the report type, report number, and date.
- The notice is visually distinct from the body text.

### FR-05 — License and citation advice (S)

The report should carry its license and a ready-to-use citation.

**Acceptance criteria**

- The first page shows a license statement with a link to the license.
- The first page shows a suggested citation for the report itself.
- The license is configurable by the author before the document begins.
- The citation matches the report metadata.

### FR-06 — Self-reference in the bibliography (M)

The report must be representable as an entry in its own reference data, so that the suggested citation and any self-citation resolve correctly.

**Acceptance criteria**

- The build can generate a self-reference entry from the report metadata.
- The self-reference is excluded from the ordinary reference list unless the author requests it.
- A missing self-reference produces a clear, actionable error rather than a silently wrong citation.
- In the classic BibTeX workflow the self-reference is not required, because the suggested citation is composed directly from the report metadata.

### FR-07 — Bibliography support (M)

The class must provide a working bibliography configuration suitable for technical reports, with an opt-in path for classic BibTeX workflows.

**Acceptance criteria**

- Authors can add one or more bibliography databases.
- Citations and the reference list compile without manual style configuration.
- Numeric citation order is stable and reproducible.
- Reference metadata such as URLs, DOIs, and access dates is rendered.
- A class option selects a classic BibTeX workflow instead of the default backend; in that mode the author supplies the bibliography style and database explicitly, and the suggested citation is still composed from the report metadata.

### FR-08 — Language support (S)

The class must support reports written in English and in German.

**Acceptance criteria**

- English is the default language.
- German is selectable and affects language-dependent typography and generated text.
- Language-specific unit formatting follows the selected language.

### FR-09 — Code and data listings (S)

The class must support formatted code and data listings, including JSON.

**Acceptance criteria**

- Inline and block listings are available.
- JSON listings are syntax-highlighted.
- Non-ASCII characters in listings do not break compilation.
- Listing captions integrate with the cross-reference system.

### FR-10 — Scientific authoring aids (S)

The class must provide the constructs commonly needed in lab and project reports.

**Acceptance criteria**

- Tables and figures can be captioned and cross-referenced.
- Tables can use flexible-width columns and rule commands.
- Acronyms can be declared and used.
- Physical quantities and units can be typeset consistently.
- TODO notes can be added and collected.
- Quotations use typographically correct quotation marks.

### FR-11 — Examples and templates (M)

The package must ship working examples that cover the intended use cases.

**Acceptance criteria**

- A minimal working example exists.
- A complete, submission-like technical report exists.
- Lab-report examples exist for both a requirements-oriented and a design-oriented report.
- A testbed example exists for experimentation and evaluation.
- Every shipped example compiles with the supported toolchain.

### FR-12 — User documentation (M)

The package must document installation, class options, the metadata model, examples, and toolchain requirements.

**Acceptance criteria**

- The documentation explains how to install the package from the distributed archive.
- The documentation lists every supported class option and its effect.
- The documentation explains the metadata interface and the self-reference requirement.
- The documentation states the supported toolchain and the language options.

### FR-13 — Anonymous review copies (S)

The class should be able to produce a review copy that does not reveal the authors or their institution.

**Acceptance criteria**

- A single option produces an anonymous title block, notice, and suggested citation.
- Author-identifying PDF metadata is not emitted in anonymous mode.
- The same source still produces the camera-ready version when the option is omitted.
- Content that cannot be anonymised automatically can be marked for redaction in the source.

### FR-14 — CTAN-ready distribution (M)

The project must produce an archive that satisfies CTAN packaging expectations.

**Acceptance criteria**

- The archive contains the class source, generated installation files, documentation, license, and examples.
- The archive installs cleanly with the documented installation procedure.
- The archive does not contain build caches or transient compiler output.

## 5. Non-functional requirements

### NFR-01 — Reproducibility (M)

The same source, compiled with the supported toolchain, must produce materially identical output on repeated runs and across supported TeX Live versions.

### NFR-02 — Beginner usability (M)

A student who starts from a shipped example must be able to produce a report by editing only the marked metadata and content sections. The example must not require the author to understand the class internals.

### NFR-03 — Institutional defaults without lock-in (S)

Defaults may reflect the issuing institution, but every default must be overridable through the documented metadata interface. A report from another institution must not require editing the class.

### NFR-04 — Backward compatibility (S)

Author-facing metadata commands, class options, and documented constructs must remain stable across minor releases. Removals or semantic changes require a documented migration note.

### NFR-05 — Maintainability and consistency (M)

Shared layout behavior must remain consistent with `iaria` and `iaria-lite`. Intentional divergence must be documented in the architecture.

### NFR-06 — Documentation quality (M)

Documentation must cover the metadata model, the self-reference requirement, and the toolchain, because these are the parts most likely to confuse a beginner.

### NFR-07 — Licensing (M)

The package must be distributable under the LaTeX Project Public License, version 1.3c or later, with consistent license metadata across source, documentation, and distribution.

### NFR-08 — Distribution hygiene (S)

Build artifacts, editor backups, and transient compiler files must not leak into the CTAN archive or the repository history.

### NFR-09 — Output accessibility (S)

The PDF should keep working hyperlinks, meaningful metadata, selectable text, and correct Unicode copy-and-paste behavior for the supported engine.

## 6. Constraints

| ID | Constraint |
| :--- | :--- |
| C-01 | The layout is IEEE-like, not an official IEEE template. It must not be presented as IEEE conformance. |
| C-02 | The class supports the pdfLaTeX, XeLaTeX, and LuaLaTeX engines. Its default bibliography backend is fixed by the class; an opt-in class option additionally enables classic BibTeX workflows so that authors who cannot use the default backend are not forced to abandon the class. |
| C-03 | The report number is assigned externally. The class must not invent or validate a real report number. |
| C-04 | Default institutional identity may ship with the class, but must never prevent another institution from using it. |
| C-05 | The package is distributed through CTAN and must follow CTAN's metadata, licensing, and archive conventions. |
| C-06 | The package must be maintained in step with its sibling projects; a change to shared layout behavior is incomplete until the siblings are assessed. |
| C-07 | Authors remain responsible for the scientific content and for following any institutional publication rules. |

## 7. Assumptions and open questions

- The primary audience is a university lab that issues numbered technical reports, but the class should remain usable elsewhere.
- English is the default language; German support is expected for local reports.
- A self-reference entry is always required at build time, even when the author does not cite the report.
- Whether a one-column variant should be offered is an open question; the current scope is two-column only.
- The same typographic identity is preserved across the supported engines, so a report looks the same regardless of the engine used to build it.

## 8. Verification approach

| Check | Applies to |
| :--- | :--- |
| Compile every shipped example and confirm zero errors. | FR-01, FR-11, NFR-01 |
| Compile the fast acceptance example with pdfLaTeX, XeLaTeX, and LuaLaTeX and confirm zero errors. | FR-01, NFR-01 |
| Inspect the log for unresolved references, missing glyphs, and package warnings. | FR-01, NFR-01 |
| Inspect the embedded fonts of the engine-specific outputs and confirm the Times-compatible text and math families. | FR-01, NFR-01 |
| Change every metadata field and confirm it appears in the title block, notice, and citation. | FR-02, FR-04, FR-05, FR-06 |
| Compile with German selected and inspect language-dependent output. | FR-08 |
| Compile a report with code, tables, figures, acronyms, units, and TODO notes. | FR-09, FR-10 |
| Build the distribution archive and install it into a clean TeX tree. | FR-14, NFR-07, NFR-08 |
| Compile the examples with and without the anonymous-review option and compare the visible metadata. | FR-13 |
| Review documentation against the metadata interface in the architecture. | FR-12, NFR-06 |

## 9. Traceability

| Requirement group | Architecture section |
| :--- | :--- |
| FR-01 | Class component; font configuration |
| FR-02, FR-03, FR-04 | Metadata variable layer; title and notice block |
| FR-05, FR-06 | License and self-reference subsystem |
| FR-07 | Bibliography subsystem |
| FR-08 | Language configuration |
| FR-09, FR-10 | Authoring-aid layer |
| FR-11 | Examples component |
| FR-12 | Documentation component |
| FR-13 | Anonymous review block |
| FR-14, NFR-07, NFR-08 | Build and release pipeline; distribution layout |
| NFR-05 | Cross-package synchronization |
