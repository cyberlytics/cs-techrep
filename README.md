
# cs-techrep - Technical Reports in Computer Science and Software Engineering

This repository hosts the source code for the [CTAN](https://ctan.org/) package [cs-techrep](https://ctan.org/pkg/cs-techrep).


This package provides a class for the creation of technical reports in computer science and software engineering. The style is a two-column format similar to IEEE. It is intended for lab reports and provides a beginner-friendly template example.

The class ships lab-specific default metadata (author list, department, institution, and address). Users outside the originating lab should override these values with the `\cstechrepSet...` commands before `\maketitle`.

The class option `double-blind` (aliases: `doubleblind`, `anonymous`) replaces author and institution metadata with anonymous placeholders and provides `\anonymize` for inline redaction in review copies.


DISCLAIMER: The cs-techrep class is engine-agnostic: it works with pdfLaTeX, XeLaTeX, and LuaLaTeX. By default it uses biblatex with a biber backend (including the generated self-reference entry). The class option `bibtex` disables biblatex and lets authors use classic BibTeX with `\bibliographystyle`/`\bibliography`; in that mode the license and citation footer is composed from the metadata variables, so no self-reference entry is needed. The `bibtex` option is mutually exclusive with biblatex-specific commands such as `\addbibresource`, `\printbibliography`, or `\textcite`.

If you just want to extend you LaTeX installation please download the [cs-techrep package from CTAN](https://ctan.org/pkg/cs-techrep) and follow the installation instructions.

If you want to extend the package please follow this guideline.

## Building the package

To build the package from source clone this repository:

```bash
$ git clone https://github.com/cyberlytics/cs-techrep.git
```

and run `make`:

```bash
$ make dist
```

This will create the zip file `dist/cs-techrep.zip` with the complete installation package as it can be downloaded from CTAN.

All build artifacts without the archive itself can be build with:

```bash
$ make compile
```

The repository can be cleaned up with:

```bash
$ make clean
```

## The source files

* `dependencies/` contains third party tools that are needed for compilation
* `doc/cs-techrep.tex` The user documentation of the cs-techrep class
* `patch/` Files needed for patching generated artifacts
* `src/cs-techrep.cls` The LaTeX class of the package
* `static` All files that will be added unchanged to the CTAN package like `README` and template sources

## Build artifacts

All build artifacts can be found in `build`. The `Makefile` builds the following artifacts:

* `cs-techrep.ins` and `cs-techrep.dtx` which contains the LaTeX installation package and the documentation source.
* `cs-techrep.pdf` the documentation of the class
* `*-example-*.pdf` include TEX+PDF example based on this class

## Build dependencies

The build environment needs the following Unix tools to be installed:

* GNU make
* LaTeX (inclduding `latexmk`)
* perl
* Unix commandline: bash, echo, cp, mv, rm, ed, cut, mkdir, head

## Contact

* [Christoph P. Neumann <cyberpetaneuron@gmail.com>](mailto:cyberpetaneuron+cstechrep@gmail.com)