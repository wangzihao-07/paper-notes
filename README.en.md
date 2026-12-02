# Paper Reading Notes

> A personal collection of close-reading notes on research papers, organized by discipline. The target reader is a **beginner** (with basic calculus and linear algebra). Every note is written in a **"keep asking why"** style: it refuses to stop at *what* something is, and keeps pushing until *why it has to be that way*.

- **Structure**: one-sentence summary → background and motivation → core concepts → section-by-section close reading → math modeling → risks / limitations / future directions → comparisons → Q&A → self-test → glossary.

## Modules

| Module | Directory | Papers |
| --- | --- | --- |
| **Biomedical Engineering (BME)** | [bme/](bme/) | **9** |
| **Artificial Intelligence (AI)** | [ai/](ai/) | **1** |
| **Neuroscience** | [neuroscience/](neuroscience/) | **2** |
| **Biology** | [biology/](biology/) | **1** |

Per-module paper lists live in each module's `README.md` (English: `README.en.md`).

## Directory layout

```
paper-notes/
├── README.md
├── bme/
│   ├── README.md
│   └── papers/
│       └── <paper-slug>/
│           ├── <paper-slug>.md
│           └── images/
│               ├── *.png
│               └── paper-figures/
│                   └── NOTICE.md
├── ai/
│   ├── README.md
│   └── papers/
├── neuroscience/
│   ├── README.md
│   └── papers/
└── biology/
    ├── README.md
    └── papers/
```

## Notices

- **Paper facts** in the notes (authors, DOI, data, conclusions) are taken from the original papers. The **personal analysis and additions** (risks, limitations, why a derivation is needed, etc.) are the compiler's own work; please credit the source when reusing them.
- Copyright in the papers belongs to the original authors and their publishers. This repository is for study and discussion only.
- The **original figures** under each note's `images/paper-figures/` belong to the original authors and publishers and are reproduced here for study and commentary only; see the `NOTICE.md` in each directory. For any other use, please obtain permission yourself.

> This repository was compiled with the assistance of **Claude Code**.
