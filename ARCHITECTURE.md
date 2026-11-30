# Architecture of mwaeckerlin/latex

| Entry | Value |
| --- | --- |
| Reader | Authors who compile documents with the image, developers who change it |
| Subject | The LaTeX image `mwaeckerlin/latex` and its tests |
| Basis | [FEATURES.md](FEATURES.md), [TESTS.md](TESTS.md), [README.md](README.md), `Dockerfile`, `docker-compose.yaml`, `doc/sample.tex`, `tests/` |
| Date | 2026-10-30 |

The structure follows [arc42](https://arc42.org/). Every external product is named by its function and mapped to its supplier in section 12.2.

## 1. Introduction and Goals

### 1.1 Requirements Overview

The image compiles a LaTeX document to PDF with `pdflatex` and the complete [TeX distribution](#tex-distribution), as an unprivileged user and without a shell. The user story:

1. The author places the document in `doc/` (F2).
2. `docker compose up` builds the image and runs `pdflatex -interaction=nonstopmode sample.tex` in `/doc`; another document is compiled by changing the `command` (F1, F2).
3. The PDF appears beside the source, owned by the user `somebody` (F3).

![latex user story](latex-user-story.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml latex-user-story
hide empty description
state "Document in doc/" as source
state "Image built" as built
state "pdflatex running" as running
state "PDF written" as pdf
state "Compilation failed" as failed
[*] --> source : author writes .tex
source --> built : docker compose up
built --> running : command in /doc
running --> pdf : document compiles
running --> failed : LaTeX error,\ndoc/ not writable
pdf --> [*]
failed --> source : author corrects
@enduml
```

</details>

### 1.2 Quality Goals

| # | Goal | Measured by |
| --- | --- | --- |
| 1 | No shell, no package manager in the image | the image contract (F4) |
| 2 | Every package of the distribution is found | the sample with `hyperref` compiles to one page (F1) |
| 3 | The PDF belongs to the unprivileged user | the end-to-end test reads its owner (F3) |

### 1.3 Stakeholders

| Who | Expects |
| --- | --- |
| Author | a PDF from a `.tex` file, without installing a TeX distribution |
| Developer | a small set of files: one `Dockerfile`, one compose file, one sample |

## 2. Architecture Constraints

| Constraint | Consequence |
| --- | --- |
| Images of the family come from `mwaeckerlin/…` | built on the build-only `mwaeckerlin/very-base`, shipped on `mwaeckerlin/scratch` |
| The runtime has no shell | `pdflatex` is started directly by the container engine, with its arguments in `command` |
| The image runs as `somebody` | the working directory has to be writable for that user |
| Images are built and published by the [shared workflow](#shared-workflow) | the complete distribution needs the disk space of the runner, so the caller sets `free-disk: true` |

## 3. Context and Scope

### 3.1 Business Context

![latex context](latex-context.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml latex-context
left to right direction
actor "Author" as author
folder "doc/" as doc
node "mwaeckerlin/latex" as latex
author --> doc : .tex source
doc --> latex : /doc
latex --> doc : .pdf, .aux, .log
@enduml
```

</details>

| Partner | Exchanged |
| --- | --- |
| Author | the source document and the command line of `pdflatex` |
| `doc/` | the source in, the PDF and the auxiliary files of `pdflatex` out |

### 3.2 Technical Context

| Interface | Protocol | Default |
| --- | --- | --- |
| Working directory | file system, `/doc` | `doc/` of the project in `docker-compose.yaml` |
| Command | arguments of the container | `pdflatex -interaction=nonstopmode sample.tex` |
| Log | standard output | the output of `pdflatex` |

## 4. Solution Strategy

| Goal | Answer |
| --- | --- |
| Headless image | the build stage copies `pdflatex`, its libraries and the trees `texmf-dist`, `texmf-var` and `tlpkg`; the final stage on `mwaeckerlin/scratch` holds nothing else |
| Every package available | the build installs `texlive-full` with the recommended, extra and BibTeX extra packages of the [package distribution](#package-distribution) |

## 5. Building Block View

### 5.1 Whitebox Overall System

![latex building blocks](latex-building-blocks.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml latex-building-blocks
package "mwaeckerlin" {
  package "mwaeckerlin/latex" {
    component "pdflatex" as pdflatex
    component "TeX tree" as tree
    component "Libraries" as libs
  }
  package "Base images" {
    component "very-base" as verybase
    component "scratch" as scratch
  }
}
pdflatex --> tree : classes, packages, fonts
pdflatex --> libs
verybase ..> tree : packages at build
scratch ..> pdflatex : runtime base
@enduml
```

</details>

| Block | Source | Responsibility |
| --- | --- | --- |
| pdflatex | package of the [package distribution](#package-distribution) | compiles the document |
| TeX tree | `/usr/share/texmf-dist`, `/usr/share/texmf-var`, `/usr/share/tlpkg` | classes, packages and fonts of the [TeX distribution](#tex-distribution) |
| Libraries | the libraries `ldd` lists for `pdflatex` | what `pdflatex` loads at start |

## 6. Runtime View

### 6.1 Compilation

![latex compilation](latex-compilation.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml latex-compilation
actor Author
participant "Container engine" as engine
participant "pdflatex" as pdflatex
participant "/doc" as doc
Author -> engine : docker compose up
engine -> pdflatex : start as somebody in /doc
pdflatex -> doc : read sample.tex
pdflatex -> doc : write sample.pdf, .aux, .log
pdflatex -> engine : exit code
engine -> Author : log of pdflatex
@enduml
```

</details>

A document that needs a second run, for a table of contents or references, is compiled again with the same command.

## 7. Deployment View

### 7.1 Stacks

| File | Use |
| --- | --- |
| `docker-compose.yaml` | builds the image and compiles `doc/sample.tex` in the directory `doc/` of the project |
| `tests/run-e2e.sh` | compiles the sample in a named volume that belongs to `somebody` |

### 7.2 Build and Publishing

The [shared workflow](#shared-workflow) builds the image on every push to `master` and from an hourly check when a base image changed or the image is a week old, runs `npm test` per architecture, and publishes it for amd64 and arm64 to the [image registry](#image-registry) as `latest`, `YYYYMMDD`, `<version>` and `<version>-YYYYMMDD`.

## 8. Cross-cutting Concepts

### 8.1 Security

- The image has no shell, so a document cannot start one; `pdflatex` runs with its own defaults for shell escape and file access.
- The image runs as `somebody` and writes only where that user may write.

### 8.2 Tests

`npm test` runs the docs contract, the image contract and the end-to-end compilation; [TESTS.md](TESTS.md) maps every test to its feature.

## 9. Architecture Decisions

| # | Decision | Reason | Cost |
| --- | --- | --- | --- |
| 9.1 | The complete distribution | every document compiles without a package list of its own | a large image, and a runner that needs `free-disk` |
| 9.2 | `pdflatex` as the only program | a headless image without a build tool | a document that needs several runs or `bibtex` is compiled by several commands |

## 10. Quality Requirements

### 10.1 Quality Scenarios

| # | Stimulus | Expected reaction | Test |
| --- | --- | --- | --- |
| 10.1.1 | the sample with `hyperref` | one page, exit code 0 | `pdflatex_succeeds`, `one_page_with_hyperref` |
| 10.1.2 | a shell asked for in the image | it does not exist | `tests/image-contract.sh` |

## 11. Risks and Technical Debt

### 11.1 Risks

| Risk | Effect | What reduces it |
| --- | --- | --- |
| `doc/` not writable for `somebody` | `pdflatex` cannot write the PDF | the README says the directory has to be writable for that user |

### 11.2 Technical Debt

- `docker-compose.yaml` mounts the directory `doc/` of the host, while the rules of the image family allow a host directory in a container only for persistent storage in production.

## 12. Glossary

### 12.1 Terms

| Term | Meaning |
| --- | --- |
| <a id="headless"></a>Headless | an image without a shell, without busybox and without perl |
| <a id="shared-workflow"></a>Shared workflow | `mwaeckerlin/scratch/.github/workflows/docker-image.yml`, called by `.github/workflows/docker.yml`, running on the [CI service](#ci-service) |

### 12.2 Logical Designations

<table>
<thead><tr><th>Logical designation</th><th>Description</th><th>Company in the UK</th><th>Company in Switzerland</th></tr></thead>
<tbody>
<tr><td><a id="tex-distribution"></a>TeX distribution</td><td>TeX Live, with <code>pdflatex</code> and the classes and packages it reads</td><td colspan="2">TeX Users Group, no company</td></tr>
<tr><td><a id="package-distribution"></a>Package distribution</td><td>Alpine Linux, whose TeX Live packages <code>mwaeckerlin/very-base</code> installs</td><td colspan="2">Alpine Linux project, no company</td></tr>
<tr><td><a id="container-engine"></a>Container engine</td><td>Docker Engine, which runs the image</td><td colspan="2">Docker, Inc.</td></tr>
<tr><td><a id="image-registry"></a>Image registry</td><td>Docker Hub, where the image is published</td><td colspan="2">Docker, Inc.</td></tr>
<tr><td><a id="ci-service"></a>CI service</td><td>GitHub Actions, which runs the shared workflow</td><td colspan="2">GitHub, Inc.</td></tr>
</tbody>
</table>
