# Architecture — `cs-techrep`

| Field | Value |
| :--- | :--- |
| Document | `ARCHITECTURE.md` |
| Project | `CSTR_template/cs-techrep` |
| Status | Initial baseline |
| Last updated | 2026-12-10 |
| Companion document | [REQUIREMENTS.md](REQUIREMENTS.md) |

> This document describes the **solution space**: how the package is built and why.
> Requirements and publisher rules live in [REQUIREMENTS.md](REQUIREMENTS.md).

## 1. System context

`cs-techrep` is a report-oriented layer over `IEEEtran`. It adds a metadata variable system, a self-reference mechanism, a license/citation footer, a bibliography configuration, and a broad authoring-aid layer aimed at lab and project reports.

```text
                         +-----------------------------------+
                         |   institutional / lab conventions |
                         |   report numbering / identity     |
                         +-----------------+-----------------+
                                           | constrains
                                           v
  Author  ----- writes ----->  +-------------------------+  ---- compiles ---->  PDF
                               | cs-techrep class        |
                               | + examples + docs       |
                               +-----+-------------+-----+
                                     |             |
                        builds on    |             |  packaged as
                                     v             v
                              +-------------+  +-----------+
                              |  IEEEtran   |  |   CTAN    |
                              |  base class |  |  archive  |
                              +-------------+  +-----------+

  TeX toolchain: pdfLaTeX, XeLaTeX, or LuaLaTeX + biber-backed bibliography processing
```

### External actors and systems

| Actor / system | Relationship |
| :--- | :--- |
| Author | Provides report content and metadata, and selects options. |
| Issuing lab / institution | Sets identity defaults and assigns report numbers. |
| IEEEtran | Supplies the base class and two-column layout. |
| TeX distribution | Supplies engine, fonts, and third-party packages. |
| Bibliography processor | Resolves the report's bibliography databases, including the self-reference. |
| CTAN | Distributes the packaged archive. |

## 2. Repository layout

```text
cs-techrep/
├── src/cs-techrep.cls                 # the class (single source of truth)
├── doc/cs-techrep.tex                 # user documentation source (ltxdoc)
├── static/                            # copied verbatim into the CTAN archive
│   ├── README
│   ├── docstrip.cfg
│   └── cs-techrep-example-ctan.zip    # shipped example bundle
├── patch/msg.txt                      # appended to the generated .ins file
├── dependencies/makedtx-1_2.zip       # build tool, vendored
├── examples/                          # development and acceptance examples
├── tools/                             # local helper scripts
├── Makefile                           # compile / dist / clean pipeline
├── dist/cs-techrep.zip                # release artifact (generated)
└── build/                             # intermediate artifacts (generated)
```

| Path | Responsibility |
| :--- | :--- |
| `src/cs-techrep.cls` | Class implementation: option handling, base class, metadata variables, title/notice block, bibliography, license footer, authoring aids. |
| `doc/cs-techrep.tex` | Human documentation in `ltxdoc` form; converted to `.dtx` by the build. |
| `static/` | Files that must appear unchanged in the CTAN archive. |
| `patch/msg.txt` | Post-processing message inserted into the generated installation file. |
| `dependencies/` | Vendored `makedtx`. |
| `examples/` | Executable specification of supported usage; each directory carries a copy of the class. |
| `Makefile` | Canonical build interface. |
| `_cpn_*.cmd` | Windows convenience wrappers. |

## 3. Components

### 3.1 Class component (`src/cs-techrep.cls`)

| Block | Responsibility |
| :--- | :--- |
| Option markers | Global counters record `subfig`, `subcaption`, `pbalance`, `flushend`, `double-blind`; a boolean records whether the default bibliography backend (`biblatex`) is enabled. |
| Option declarations | Declares package-specific options, ignores `onecolumn`, forwards unknown options to `IEEEtran`. |
| Base class | Loads `IEEEtran`. |
| Metadata variables | Defines the ten report variables and their setters, then supplies defaults. |
| Typography and language | Babel (`ngerman`, `main=english`), engine-dependent font selection (`tgtermes` + `newtxmath`, or TeX Gyre Termes/Heros/Cursor + TeX Gyre Termes Math), `upquote`, URL breaking, `newtxtt` (pdfTeX only), input/output encoding (pdfTeX only). |
| Microtypography | `microtype` in final mode (pdfTeX options), ligature control for typewriter text (pdfTeX only). |
| Scientific authoring | `graphicx`, `ccicons`, `diagbox`, `xcolor`, `relsize`, `acronym`, `listings`, `tabularx`, rule aliases, `paralist`. |
| Bibliography | Default: `biblatex` with numeric compressed citations, biber backend, and a self-reference category. The `bibtex` class option disables it and leaves style and databases to the author. |
| TODO notes | `todonotes` and the `\TODO` wrapper. |
| Captions and floats | `caption`/`floatrow` placement, caption separator patch, `stfloats` with footnotes below floats. |
| Units and references | `siunitx` with German locale, `hyperref`, `hypcap`, `cleveref`, `csquotes`. |
| Math and symbols | `amsmath` (AMS symbols come from `newtxmath` or `unicode-math`), `\powerset` via MnSymbol. |
| License and citation | `doclicense` configuration and the first-page footer. |
| PDF text extraction | `glyphtounicode` and `\pdfgentounicode=1` (guarded; only defined under pdfTeX). |
| Landscape and helpers | `lscape`, `pdflscape`, `afterpage`, `\filecontentsForceExpansion`, `\eg`, `\ie`, `\hydash`. |
| Title and notice | Applies the metadata variables to the title, author block, and special paper notice. |
| Anonymous review | Replaces author and institution metadata, the author block, the self-reference, and PDF metadata, and defines `\anonymize`. |
| Optional features | Conditionally loads `subfig`/`subcaption` and `pbalance`/`flushend`. |
| Final utilities | `extdash`. |

### 3.2 Metadata variable layer

The class defines a small variable system rather than a key-value interface:

- `\DefcstechrepVar{Name}` creates `\cstechrepName` (the value) and `\cstechrepSetName{...}` (the setter).
- Ten variables exist: author list for typesetting, author list for the bibliography, title for typesetting, title for the bibliography, department, institution, address, report type, year, month, number, and language.
- Defaults are assigned immediately after the variable definitions, so a document that sets nothing still compiles.
- The class installs the variables into the title block by reference, not by value. Because the title and author macros store the variable tokens, a document may call the setters **after** `\documentclass` and still get the updated values at typesetting time. This is why the examples can keep all editable metadata in one clearly marked preamble block.

The two author forms and two title forms exist because typeset text and bibliography data have different escaping and line-breaking needs.

### 3.3 License and self-reference subsystem

The first page footer is produced by a redefined `ps@IEEEtitlepagestyle`. It renders:

1. the configured license icon, name, and URL, and
2. a suggested citation generated with `\fullcite{selfref}`.

The self-reference is a bibliography entry with the reserved key `selfref`:

- The class adds `selfref.bib` as a bibliography resource at load time.
- It declares a `selfref` bibliography category and adds the key to that category.
- The recommended bibliography call is `\printbibliography[notcategory=selfref]`, so the report does not list itself among its own references.
- The examples generate `selfref.bib` from the metadata with a `filecontents*` environment. `\filecontentsForceExpansion` makes the metadata macros expand inside that environment.
- A missing `selfref.bib` is a hard build error. The documentation and examples treat the file as mandatory.

### 3.4 Documentation component (`doc/cs-techrep.tex`)

Authored as `ltxdoc`, converted into `cs-techrep.dtx` by `makedtx`, and typeset to `cs-techrep.pdf`.

### 3.5 Examples component (`examples/`)

| Example | Purpose |
| :--- | :--- |
| `cs-techrep-example-ctan` | Submission-like report shipped to CTAN. |
| `cs-techrep-example-doubleblind` | Demonstrates anonymous review with the `double-blind` option. |
| `cs-techrep-example-imrad` | Fast acceptance check for the common IMRAD structure. |
| `cs-techrep-example-imrad-pdftex-bibtex` | IMRAD report; pdfLaTeX + classic BibTeX (`bibtex` class option). |
| `cs-techrep-example-imrad-xetex-bibtex` | IMRAD report; XeLaTeX + classic BibTeX (`bibtex` class option). |
| `cs-techrep-example-imrad-luatex-bibtex` | IMRAD report; LuaLaTeX + classic BibTeX (`bibtex` class option). |
| `cs-techrep-example-imrad-pdftex-biblatexbiber` | IMRAD report; pdfLaTeX + default biblatex/biber stack. |
| `cs-techrep-example-imrad-xetex-biblatexbiber` | IMRAD report; XeLaTeX + default biblatex/biber stack. |
| `cs-techrep-example-imrad-luatex-biblatexbiber` | IMRAD report; LuaLaTeX + default biblatex/biber stack. |
| `cs-techrep-example-labrep-functional-requirements` | Requirements-oriented lab report. |
| `cs-techrep-example-labrep-technical-design` | Design-oriented lab report. |
| `cs-techrep-example-mwe` | Minimal working example. |
| `cs-techrep-example-testbed` | Experimentation and evaluation report. |

The six engine/backend-specific IMRAD projects form a full cross-product matrix. They are the executable proof that the class is engine-agnostic and that either bibliography workflow works under every engine.

Each example carries its own copy of `cs-techrep.cls`. The canonical class lives in `src/`; examples are synchronized with `src/_cpn_copyIntoExamplesFolder_cls.cmd`. Never edit an example copy as the source of truth.

### 3.6 Packaging component

`Makefile`, `static/`, `patch/`, and `dependencies/` together turn source into a CTAN archive.

## 4. Dependency inventory

| Layer | Package | Role |
| :--- | :--- | :--- |
| Base class | `IEEEtran` | Two-column layout, author block, base typography. |
| Language | `babel` (`ngerman`, `main=english`) | Language-dependent typography and generated text. |
| Typography (pdfTeX) | `tgtermes` | Scalable TeX Gyre Termes text font. |
| Typography (pdfTeX) | `newtxmath` | Times-compatible mathematical fonts. |
| Typography (XeTeX/LuaTeX) | `fontspec`, `unicode-math` | OpenType TeX Gyre Termes/Heros/Cursor and TeX Gyre Termes Math. |
| Engine detection | `iftex` | Chooses the font and encoding branch. |
| Typography | `microtype` | Protrusion and expansion; always in final mode (pdfTeX options). |
| Typography | `relsize` | Relative size commands such as `\textsmaller`. |
| Typography (pdfTeX) | `newtxtt` | Typewriter font for code. |
| Encoding (pdfTeX) | `inputenc` (`utf8`) | UTF-8 source input. |
| Encoding (pdfTeX) | `fontenc` (`T1`) | T1 output encoding. |
| Graphics | `graphicx` | Figure inclusion. |
| Graphics | `ccicons` | Creative Commons icons. |
| Tables | `diagbox` | Diagonal lines in table cells. |
| Tables | `tabularx` | Flexible-width columns. |
| Colour | `xcolor` (`cmyk`, `table`) | Colour support, including table colour commands. |
| Structure | `acronym` | Acronym declarations and lists. |
| Structure | `paralist` | Compact lists. |
| Code | `listings` | Code and data listings, including a custom JSON language. |
| Bibliography (default) | `biblatex` | Citation and reference formatting; biber backend. |
| Bibliography (`bibtex` option) | none | The class loads no bibliography package; the author uses standard BibTeX and the metadata-based footer. |
| Notes | `todonotes` | TODO notes; wrapped by `\TODO`. |
| Captions | `caption` | Caption look and feel. |
| Floats | `floatrow` | Caption placement (table above, figure below). |
| Floats | `stfloats` | Footnotes below floats; floats in two-column layouts. |
| Units | `siunitx` | Quantities and units; German locale when German is active. |
| Links | `hyperref` | Links and metadata. |
| Links | `hypcap` | Correct jumping to figures. |
| Links | `url` | URL typesetting and breaking. |
| References | `cleveref` | Typed cross-references. |
| Quotations | `csquotes` | Context-aware quotation marks. |
| Math | `amsmath` | Mathematical typesetting; AMS symbols come from `newtxmath` or `unicode-math`. |
| Symbols | MnSymbol (font setup) | `\powerset`. |
| Identity | `orcidlink` | ORCID icons. |
| License | `doclicense` | License icon, name, and URL. |
| Misc | `upquote` | Correct quote characters in verbatim. |
| Misc | `xspace` | Spacing helper (loaded; `\eg`/`\ie` use explicit spacing). |
| Misc | `extdash` | Breakable dashes via `\-/`. |
| Misc | `lipsum` | Placeholder text in examples. |
| Misc | `tcolorbox` | Coloured boxes with listing support. |
| Misc | `lscape`, `pdflscape`, `afterpage` | Landscape pages and delayed page operations. |
| Optional | `subfig` / `subcaption` | Mutually exclusive subfigure authoring styles. |
| Optional | `pbalance` / `flushend` | Mutually exclusive column-balancing strategies. |

### 4.1 Bibliography configuration

- `defernumbers=true` because the report self-cites; `sorting=none`, `sortcites=false`.
- `citestyle=numeric-comp`, `bibstyle=numeric`, `backend=biber`, `bibencoding=utf8`.
- `maxbibnames=99` so the reference list is not truncated, while `maxnames=5`/`minnames=1` govern in-text citations.
- `urldate=iso` with `seconds=true`.
- `\let\blx@rerun@biber\relax` works around citation numbers becoming `0` in arXiv builds when `defernumbers=true`.
- `\DeclareRedundantLanguages{en}{...}` neutralizes incorrect `en` fields from reference managers.
- A custom cite command `\citemonth` renders the numeric month field as a month name for the report notice.
- `\bibfont` is `\normalfont\small`.

### 4.2 Language and unit configuration

English is the main language with German available. Babel shorthands are enabled for German-style hyphenation inside English text. `siunitx` switches to the German locale when German is active. Typographic quotation shortcuts are defined for both language contexts.

### 4.3 PDF and license configuration

`doclicense` is loaded with `hyperxmp=false`; authors can pass license options before `\documentclass`. The footer uses `\doclicenseURL`, `\doclicenseIcon`, `\doclicenseLongNameRef`, and `\doclicenseNameRef`. Unicode copy-and-paste support is provided by `glyphtounicode` and `\pdfgentounicode`, which are pdfTeX-specific by design.

## 5. Interfaces

### 5.1 Class options

| Option | Effect |
| :--- | :--- |
| `conference` | Passed to `IEEEtran` (used by the report examples). |
| `a4paper` | Passed to `IEEEtran`. |
| `subfig` | Loads `subfig` with `caption=false,font=footnotesize`; use `\subfloat`. |
| `subcaption` | Loads `subcaption`; subfigure labels become parenthesised and footnotesize; use `\subfigure`. |
| `pbalance` | Loads `pbalance`; incompatible with the arXiv automated process. |
| `flushend` | Loads `flushend`; arXiv-compatible but conflicts with `lineno`. |
| `double-blind`, `doubleblind`, `anonymous` | Replace author and institution metadata, the author block, the self-reference, and PDF metadata; defines `\anonymize`. |
| `onecolumn` | Ignored with `\OptionNotUsed`. |
| anything else | Forwarded to `IEEEtran` via `\PassOptionsToClass`. |

### 5.2 Metadata interface

| Setter | Meaning |
| :--- | :--- |
| `\cstechrepSetAuthorListTex{...}` | Author list for typesetting; comma-separated. |
| `\cstechrepSetAuthorListBib{...}` | Author list for bibliography data; separated by "and". |
| `\cstechrepSetTitleTex{...}` | Title for typesetting; may contain manual line breaks. |
| `\cstechrepSetTitleBib{...}` | Title for bibliography data; normally a line-break-free clone. |
| `\cstechrepSetDepartment{...}` | Issuing department or lab. |
| `\cstechrepSetInstitution{...}` | Issuing institution. |
| `\cstechrepSetAddress{...}` | Location of the institution. |
| `\cstechrepSetType{...}` | Report type, for example "Technical Report". |
| `\cstechrepSetYear{...}` | Report year. |
| `\cstechrepSetMonth{...}` | Report month, numeric. |
| `\cstechrepSetNumber{...}` | Report number, assigned externally. |
| `\cstechrepSetLang{...}` | Report language, for example `english` or `ngerman`. |

Each setter has a matching read macro (`\cstechrepAuthorListTex`, and so on) used by the class and examples.

### 5.3 Other author-facing commands

| Command | Interface |
| :--- | :--- |
| `\TODO{...}` | Coloured TODO note rendered by `todonotes`. |
| `\filecontentsForceExpansion` | Enables macro expansion inside a following `filecontents*` environment; used to generate `selfref.bib`. |
| `\enquote{...}` | Context-aware quotation marks. |
| `\cref{...}`, `\Cref{...}` | Typed cross-references. |
| `\fullcite{selfref}` | Suggested citation in the footer. |
| `\printbibliography[notcategory=selfref]` | Recommended reference-list call. |
| `\eg`, `\ie` | Spaced abbreviations. |
| `\hydash` | Breakable hyphen. |
| `\toprule`, `\midrule`, `\bottomrule` | Rule aliases without the `booktabs` package. |
| `\powerset` | Power-set symbol. |

## 6. Build and release pipeline

```text
src/cs-techrep.cls ─┐
doc/cs-techrep.tex ─┼─> makedtx ─> build/obj/cs-techrep.dtx
LICENSE ────────────┘              build/obj/cs-techrep.ins  (patched with patch/msg.txt)
                                          │
                                          v
                                    latexmk (pdf)
                                          │
                                          v
                                   build/doc/cs-techrep.pdf

static/* ──> build/dist/cs-techrep/  (README, docstrip.cfg)
                    │
                    ├─ unzip cs-techrep-example-ctan.zip -> template/
                    ├─ add cs-techrep.ins, cs-techrep.dtx, cs-techrep.pdf
                    └─ zip -> dist/cs-techrep.zip
```

### 6.1 Commands

| Command | Result |
| :--- | :--- |
| `make` / `make compile` | Builds `.ins`, `.dtx`, and the documentation PDF. |
| `make dist` | Builds the CTAN archive `dist/cs-techrep.zip`. |
| `make clean` | Removes `build/` and `dist/`. |

### 6.2 Toolchain

- GNU make, a TeX distribution with `latexmk`, Perl, and standard Unix text/file utilities.
- `makedtx` is unpacked from the vendored archive into `build/tools/`.
- The Makefile invokes `texliveonfly --compiler=latexmk --arguments='-shell-escape -pdf'`.
- The CTAN build can be reproduced in the `cyberlytics/ctan-prep:latest` Docker image.

### 6.3 CTAN archive layout

```text
cs-techrep.zip
└── cs-techrep/
    ├── README
    ├── COPYING
    ├── docstrip.cfg
    ├── cs-techrep.ins
    ├── cs-techrep.dtx
    ├── cs-techrep.pdf
    └── template/            # extracted cs-techrep-example-ctan.zip
```

## 7. Key decisions

### ADR-001 — Inherit from `IEEEtran`

**Decision.** Load `IEEEtran` and add the report-specific layers on top.

**Rationale.** The target look is explicitly IEEE-like. Inheritance provides the two-column engine, author block, and typographic base, while keeping the report-specific code small.

**Consequence.** IEEEtran behavior and bugs are inherited. Changes to shared layout must be evaluated against the IARIA siblings.

### ADR-002 — Use a variable indirection layer for metadata

**Decision.** Define each metadata value as a macro and each setter as a global redefinition, then reference the macros from the title block.

**Rationale.** A key-value package would add a dependency for a small, fixed metadata model. Macro indirection is lightweight, works with the existing examples, and lets authors edit metadata in one block after `\documentclass`.

**Consequence.** Setters are global and order-sensitive only in the sense that the last assignment wins. The two-form author and title fields are required because typeset and bibliography forms differ.

### ADR-003 — Generate the self-reference through the bibliography system

**Decision.** Keep a reserved `selfref` key in a generated `selfref.bib`, register it in a dedicated category, and render the suggested citation with `\fullcite{selfref}`.

**Rationale.** The suggested citation must be typographically identical to a reference-list entry. Reusing the bibliography engine guarantees that. The category keeps the report out of its own reference list.

**Consequence.** In the default mode `selfref.bib` is mandatory at build time and is generated by the examples from the metadata. `\filecontentsForceExpansion` exists solely to make that generation work. In `bibtex` mode no self-reference entry is generated; `\cstechrepCitationNotice` composes the same citation from the metadata variables instead.

### ADR-004 — Opinionated bibliography configuration

**Decision.** Configure `biblatex`/biber inside the class with numeric compressed citations and report-appropriate name limits. Offer a `bibtex` class option that suppresses that configuration and leaves the bibliography workflow to the author.

**Rationale.** Technical reports need a working default, not a menu. Authors should not have to assemble a bibliography preamble. Some authors and institutions nevertheless mandate classic BibTeX, so a single opt-in switch avoids forcing them to abandon the class and reimplement its report layout.

**Consequence.** The default remains tied to `biblatex`/biber, but not to an engine: it compiles under pdfLaTeX, XeLaTeX, and LuaLaTeX. With `bibtex` the class loads no bibliography package; `\citemonth` and `\cstechrepCitationNotice` fall back to metadata-based definitions, and biblatex-only commands such as `\addbibresource` and `\printbibliography` are unavailable. This differs from `iaria-lite`, which loads `iaria` in `bibtex` mode and leaves the bibliography stack entirely to the document.

### ADR-005 — Make license and citation advice first-class output

**Decision.** Render a license statement and a suggested citation in the first-page footer.

**Rationale.** Reports are meant to be archived and cited. Putting the license and the citation where the reader sees them removes ambiguity and reduces broken citations.

**Consequence.** The footer is coupled to `doclicense` and to the self-reference entry. A report that changes its license must pass the option before `\documentclass`.

### ADR-006 — Ship institutional defaults, but keep them overridable

**Decision.** Default department, institution, address, and author list reflect the issuing lab; every default has a setter.

**Rationale.** Most reports come from the same lab, so defaults reduce setup. Other institutions must still be able to use the class.

**Consequence.** The defaults are placeholders and must not be mistaken for real metadata. The documentation must say so.

### ADR-007 — Treat code listings as a first-class authoring aid

**Decision.** Ship a JSON listing definition, a listing style, and non-ASCII handling.

**Rationale.** CS and software-engineering reports routinely include code and data. A report class that cannot present them well is not fit for purpose.

**Consequence.** `listings` is part of the supported surface. Changes to the listing style are user-visible and should be documented.

### ADR-008 — Guard pdfTeX-only Unicode extraction

**Decision.** Use `glyphtounicode` and `\pdfgentounicode=1` for copy-and-paste support, guarded by `\ifdefined\pdfgentounicode`.

**Rationale.** Correct text extraction is worth a toolchain-specific line, and the primitive exists only in pdfTeX. XeLaTeX and LuaLaTeX provide Unicode output natively, so the block is simply skipped there.

**Consequence.** The class remains compilable under all three engines; only the extraction block is pdfTeX-specific.

### ADR-009 — Examples carry a copy of the class

**Decision.** Every example directory contains `cs-techrep.cls`.

**Rationale.** Examples must compile standalone, including when extracted from the CTAN archive.

**Consequence.** Class edits must be propagated to every example. The copy script and acceptance build are the guard.

### ADR-010 — Select scalable Times-compatible fonts with matching math

**Decision.** Load `tgtermes` + `newtxmath` under pdfTeX, and `fontspec` + `unicode-math` with TeX Gyre Termes, TeX Gyre Heros, TeX Gyre Cursor, and TeX Gyre Termes Math otherwise. Wrap `\LoadClass{IEEEtran}` in narrowly scoped `silence` filters and reset `\@defaultsubs` afterwards.

**Rationale.** The legacy `times` package is Type 1 only and silently degrades to Latin Modern under the Unicode engines. TeX Gyre Termes is its modern scalable successor with extended glyph coverage and matching math, so one design serves all engines. IEEEtran hard-codes `ptm`/`phv`/`pcr` and calls `\normalfont\selectfont` during class loading, so four `TU/ptm/...` warnings are unavoidable before class code can run; the filters cover exactly those shapes and are deactivated immediately after `\LoadClass`.

**Consequence.** `lmodern` is no longer loaded. `amsmath` remains, but `amssymb`/`amsfonts` must not be loaded afterwards because `newtxmath` and `unicode-math` already provide the AMS symbols. `newtxtt`, `inputenc`, `fontenc`, and the pdfTeX `microtype` options are now inside pdfTeX branches.

## 8. Cross-package synchronization

| Concern | `iaria` | `iaria-lite` | `cs-techrep` |
| :--- | :--- | :--- | :--- |
| Base class | `IEEEtran` | `IEEEtran` (via `iaria`) | `IEEEtran` |
| IARIA layout deviations | Yes | Inherited | Partly (shared caption/float patterns) |
| IARIA citation style | Yes | No | No |
| Bibliography backend | Fixed `biblatex`/biber | `bibtex` mode forced by the wrapper; author supplies the stack | Default `biblatex`/biber; opt-in classic BibTeX via `bibtex` option |
| Caption/float configuration | Yes | Inherited | Yes |
| Optional subfigure/balancing | Yes | Inherited | Yes |
| Anonymous review | Yes | Inherited | Yes |
| Metadata variable layer | No | No | Yes |
| License/citation footer | No | No | Yes |

**Shared-change rule.** A change to option parsing, base-class interaction, caption/float configuration, subfigure handling, balancing support, or the anonymous-review layer belongs in `iaria` and reaches `iaria-lite` automatically; the `iaria-lite` examples only need their class copies refreshed. Such a change must still be evaluated for `cs-techrep`.

## 9. Known gaps and risks

| Item | Detail | Impact |
| :--- | :--- | :--- |
| Shared layout drift | Caption, float, subfigure, and balancing code is duplicated between `iaria`/`iaria-lite` and `cs-techrep`. | A fix in one family can be missed in the other. The sync matrix is the guard. |
| Example drift | Examples hold copies of the class. | A forgotten copy step ships stale examples. The root copy script now works and is the guard. |

### Resolved

| Item | Resolution |
| :--- | :--- |
| Corrupt root copy script | Replaced with the working `src/_cpn_copyIntoExamplesFolder_cls.cmd`. |
| Default report number depends on an unset year | `\cstechrepYear` now defaults to `\the\year`, so the default number expands to `TR-<current year>-99`. |
| Duplicate package load | The second `etoolbox` load was removed; the metadata layer loads it once. |
| `\usepackage` inside the class | `amsmath` is now loaded with `\RequirePackage`; `amssymb`/`amsfonts` were removed because `newtxmath` supplies the symbols. |
| Class required pdfLaTeX and the legacy `times`/`lmodern` stack | Font selection is engine-dependent (`tgtermes`+`newtxmath`, or OpenType TeX Gyre Termes/Heros/Cursor + Termes Math); `lmodern`, `amssymb`, and `amsfonts` were removed; encoding, `newtxtt`, `microtype` options, and Unicode extraction are guarded. Verified under pdfLaTeX, XeLaTeX, and LuaLaTeX. |
| Documentation copy-paste errors | The Templates section now names the `cs-techrep` distribution and the duplicate `hyperref` entry was removed. |
| Institutional defaults in the class | Called out explicitly in `README.md`. |
| Stale root class copy | The root `cs-techrep.cls` now matches `src/cs-techrep.cls`. |
| No anonymous review support | `double-blind` (aliases `doubleblind`, `anonymous`) replaces identifying metadata and defines `\anonymize`; documented in `doc/cs-techrep.tex`. |

## 10. Verification

Minimum acceptance sequence for a class change:

```bash
# 1. Build the package artifacts.
make compile

# 2. Build the CTAN archive.
make dist

# 3. Compile the fast acceptance example with the default backend.
cd examples/cs-techrep-example-imrad
pdflatex -interaction=nonstopmode -halt-on-error cs-techrep-example-imrad.tex
biber cs-techrep-example-imrad
pdflatex -interaction=nonstopmode -halt-on-error cs-techrep-example-imrad.tex
pdflatex -interaction=nonstopmode -halt-on-error cs-techrep-example-imrad.tex

# 4. Repeat the last three engine runs with xelatex and lualatex.
xelatex -interaction=nonstopmode -halt-on-error cs-techrep-example-imrad.tex
biber cs-techrep-example-imrad
xelatex -interaction=nonstopmode -halt-on-error cs-techrep-example-imrad.tex
lualatex -interaction=nonstopmode -halt-on-error cs-techrep-example-imrad.tex
biber cs-techrep-example-imrad
lualatex -interaction=nonstopmode -halt-on-error cs-techrep-example-imrad.tex

# 5. Compile one engine/backend project of each kind, e.g.:
cd ../cs-techrep-example-imrad-xetex-biblatexbiber
xelatex -interaction=nonstopmode -halt-on-error cs-techrep-example-imrad-xetex-biblatexbiber.tex
biber cs-techrep-example-imrad-xetex-biblatexbiber
xelatex -interaction=nonstopmode -halt-on-error cs-techrep-example-imrad-xetex-biblatexbiber.tex

cd ../cs-techrep-example-imrad-luatex-bibtex
lualatex -interaction=nonstopmode -halt-on-error cs-techrep-example-imrad-luatex-bibtex.tex
bibtex cs-techrep-example-imrad-luatex-bibtex
lualatex -interaction=nonstopmode -halt-on-error cs-techrep-example-imrad-luatex-bibtex.tex
lualatex -interaction=nonstopmode -halt-on-error cs-techrep-example-imrad-luatex-bibtex.tex
```

The six `cs-techrep-example-imrad-{pdftex,xetex,luatex}-{bibtex,biblatexbiber}` projects are the canonical engine × backend matrix; run all six to prove agnosticism.

Then compile the lab-report and testbed examples, and inspect each `.log` for unresolved references, missing glyphs, font warnings, and package warnings. In the default backend mode the class depends on `selfref.bib`, so confirm that the example generated it before the first bibliography run; the `bibtex` projects must instead show a metadata-composed footer and no `selfref` entry. The Windows wrappers under `examples/` provide the same sequence for local use. A `pdffonts` spot check should show TeX Gyre Termes/Cursor and, under pdfLaTeX, the `newtxmath` fonts.
