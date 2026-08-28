# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A LaTeX lecture-notes project (`book` class) for **MATH70062, Lie Algebras**, taught
by Ambrus Pal at Imperial College London in **Autumn 2024**, scribed by Sidharth
Hariharan. Derived from [Lecture-Notes-Template-2026][tpl]. There is no code, no
tests, and no linter — the deliverable is `main.pdf`.

**The course is over**, and these notes are settled rather than accumulating.

## Building

`latexmk`, `pdflatex`, `biber`, and `make4ht` are all available locally.

```bash
# Full build with bibliography, output into TeX_Outputs/ (matches .vscode config)
latexmk -pdf -outdir=TeX_Outputs main.tex
```

Compile **at least twice**: `cleveref` and the ToC depend on the `.aux` files, and
citations need a `biber` pass in between. `latexmk` works that out for itself, which
is why CI uses it.

`TeX_Outputs/main.pdf` is **committed** (a general `*.pdf` ignore is deliberately
commented out in `.gitignore`); CI republishes it as `public/LastLocallyCompiled.pdf`.
Keep it refreshed when making substantive content changes.

## Structure

`main.tex` here predates the metadata-macro convention: the course details are written
directly into `\title`, `\author` and `\date`. Leave that alone unless asked.

```
Chapters/1_Intro/                 An Introduction to the Theory of Lie Algebras
  1_1_Imp_Defs.tex                  Important Definitions and First Examples  (823 lines)
  1_2_Small_Dim.tex                 Lie Algebras of Dimension <= 3
  1_3_Solvability.tex               Solvability and Nilpotency
  1_4_Subalgebras_of_gl.tex         Subalgebras of gl(n)
Chapters/2_Rep/                   Representations of Lie Algebras
  2_1_Intro.tex                     Important Definitions and First Examples
  2_2_Killing.tex                   The Adjoint Representation and the Killing Form
  2_3_Cartan.tex                    Cartan's Criteria and the Structure Theorem
  2_4_Jordan.tex                    Generalising the Additive Jordan Decomposition ...
  2_5_sl2.tex                       The Representation Theory of sl(2)
Chapters/3_Root/                  Root Systems
  3_1_Cartan.tex                    Cartan Subalgebras
  3_2_Roots.tex                     Understanding Roots
Chapters/Appendices/              \input commented out in main.tex
  A_Identities.tex                  empty (0 lines)
```

`1_1_Imp_Defs.tex` carries ten subsections in 823 lines, and `ORGANIZATION.md` cites
it as the settling argument that **size is not the test** for what earns a subsection
— several of those are only a few lines long, kept separate because each is a distinct
idea. Do not "fix" it by merging them.

`Chapters/Appendices/A_Identities.tex` is **empty**, and its chapter's `\input` is
commented out. That is the closest thing to leftover scaffolding here; two of the four
siblings keep an `Appendices/` directory commented out the same way, so leaving it is
in keeping. Chapter 3 stops after two sections, which is where the notes stop rather
than a structural defect.

## Authoring conventions

Every theorem-like environment has a plain form and a boxed `box*` form; **prefer the
boxed form in the notes** — that is what the existing content uses.

- Orange box: `boxtheorem`, `boxproposition`, `boxlemma`, `boxcorollary`
- Cyan box: `boxdefinition`
- Magenta box: `boxconvention`, `boxnotation`, `boxlnotation` (local notation), `boxabbrev`
- Green/red box: `boxexample`, `boxnexample` (non-example), `boxcexample` (counterexample)
- Gray/red box: `boxexercise`, `boxproblem`, `boxwarning`

Numbering: `theorem` and everything sharing its counter number per *section*;
`remark`, `solution`, `convention`, `notation`, `warning`, `abbreviation` are unnumbered.
Cross-reference with `cleveref` — **always `\Cref`, never `\cref`** — and label as
`Ch<N>:<Kind>:<Name>`, with chapters as `Ch<N>:CH`.

Two reference files under `.claude/` carry the conventions, and the skills point at
them rather than restating them:

- **`.claude/STYLE.md`** — how a passage *reads*: the prose voice, the LaTeX
  mechanics, the label scheme and the macro naming conventions. It names four sibling
  repositories as the corpus to imitate, and **this repository is one of them**, so
  its own settled chapters are the nearest corpus there is.
- **`.claude/ORGANIZATION.md`** — where a passage *lives*: the generality ladder that
  decides what earns a chapter, a section and a subsection, plus the naming
  conventions and the format and ownership of `TOPICS.md`.

## The skills

`.claude/skills/`, shared with [Lecture-Notes-Template-2026][tpl] and the sibling
notes repositories. Seven of them:

| Skill | Acts on | Latitude |
| --- | --- | --- |
| `/post-lecture` | one lecture, end to end | composition; owns scope and order only |
| `/address-comments` | `% [CLAUDE]` directives | do exactly what the directive says |
| `/fill-sorries` | `\sorry` markers | work out the mathematics; decide and report |
| `/check-correctness` | what is already written | fix what is false; every change adjudicated |
| `/integrate` | one lecture's raw notes | place new material; never restructure |
| `/organize` | the notes as they stand | rearrange only; add and delete nothing |
| `/americanise` | British spellings | spelling only; never the mathematics |

**This course is over, so two of the seven have nothing to do here.**
`/post-lecture` is the after-lecture pipeline — fill, address, check, respell,
integrate, on one branch and one pull request — and `/integrate` is its last phase.
Both need a lecture to process. They also read from a reusable inbox
(`todays_lecture.tex`) that the template ships and this repository deliberately does
not have; if the author resumes writing up material, copy it from the template first.

The other five all apply to settled notes.

**Two skills do mathematics, under opposite constraints.** `/fill-sorries` supplies an
argument that does not exist, so it has the freest hand in the repository.
`/check-correctness` overwrites one that does, so it changes as little as it can, puts
*every* candidate correction to an independent agent before applying it, and — if it
changed anything — has the result reviewed by two further independent agents on the
pull request. It is the only skill whose subject is whether what is written is *true*.

`\sorry` is the red marker for an unfilled gap. **There are 55 here**, second only to
LogicNotes among the siblings, which makes `/fill-sorries` the skill this repository
has most use for — pointed at a few passages at a time, since it writes mathematics
nobody has checked.

`% [CLAUDE]` is the other inline marker — a small, specific writing job the author
delegated during a lecture. There are none here at present. Do not treat one as
ordinary commented-out content, and do not delete one without addressing it.

Three markers record where the notes are no longer purely the lecturer's, and a skill
writes all of them:

| Marker | Written by | Means |
| --- | --- | --- |
| `% [FILLED]` | `/fill-sorries` | an argument supplied that the lecture did not give |
| `% [CORRECTED]` | `/check-correctness` | a statement changed, original quoted for revert-by-eye |
| `% [SUSPECT]` | `/check-correctness` | believed wrong, left unchanged, awaiting the author |

Never write a `% [CLAUDE]` marker: that is the author's channel, and one written by a
skill is work the next run will silently do.

**There is no `TOPICS.md` here yet.** It is the running map of topic to
chapter/section, `/organize` owns it, and `/organize` creates it on its first run
following the format in `ORGANIZATION.md`. It was left uncreated rather than written
from the outside, because every line in it has to be traceable to a lecture and this
course's lecture dates are not recoverable from the repository.

New macros go in `TeX_Setup/shortcuts.tex`, never inline. Lie-theoretic additions go under the `% LIE ALGEBRAS` banner at the end of the file, following the naming conventions in `STYLE.md`.

## Publishing

`.github/workflows/publish-latex.yml` runs on every push/PR to `main`. It is a
**caller**: the build itself is a reusable workflow published by
[Lecture-Notes-Template-2026][tpl] and shared with the sibling notes repositories, so
a fix to the build reaches all of them rather than having to be applied seven times.
**To change how the notes are built, change the template.**

[tpl]: https://github.com/thefundamentaltheor3m/Lecture-Notes-Template-2026

The build compiles `main.pdf` with `latexmk` (so `biber` runs and the bibliography
resolves) and uploads it as an artifact; where that PDF then goes depends on the
trigger:

- **push to `main`** — published to the `gh-pages` root, so
  `https://thefundamentaltheor3m.github.io/LieAlgebrasNotes/main.pdf` updates, and
  attached to the `Current` release. The committed `TeX_Outputs/main.pdf` is
  republished alongside it as `LastLocallyCompiled.pdf`.
- **pull request** — published to `preview-<PR number>/` on the same site and linked
  from a comment on the pull request, so an unmerged draft never overwrites the
  published notes. `preview-cleanup.yml` deletes the directory when the PR closes.

The build fails loudly (`-halt-on-error`), so a broken document breaks CI rather than
publishing a broken PDF — compile locally before pushing.

CI does not install `texlive-full`; it installs exactly the packages listed in the
template's `.github/texlive-packages.txt` into a cached tree. That manifest is
**shared**, so **adding a `\usepackage` to `TeX_Setup/packages.tex` means accounting
for it in the template**. A repository-local copy would override the shared one and
then have to be maintained separately; prefer adding upstream.
