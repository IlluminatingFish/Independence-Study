NB-FLIP Independent Study Report -- editable LaTeX project

This is an English, single-column research-report draft, using the standard
article class. It is not an official university, ACM, or IEEE template.

OVERLEAF AND GITHUB
Repository: https://github.com/IlluminatingFish/Independence-Study
This repository was created from the user's Overleaf project.
1. Open the linked project in Overleaf.
2. Open Integrations > GitHub (or Menu > GitHub in the old interface).
3. Choose Pull GitHub changes into Overleaf, then recompile.
4. Use main.tex as the main document and pdfLaTeX as the compiler.
5. Fill in department/university and supervisor in metadata.tex.
The author name is preserved exactly from the initial Overleaf import.

GitHub synchronization is manual. A push to GitHub does not itself update
the Overleaf editor or prove that an Overleaf compile has succeeded.
See https://docs.overleaf.com/integrations-and-add-ons/git-integration-and-github-synchronization/github-synchronization

FILES
main.tex                 Document entry point and styling.
metadata.tex             Author metadata and affiliation/supervisor placeholders.
sections/                Editable draft text, divided by topic.
references.bib           Verified starting bibliography; expand before submission.
figures/                 Unchanged copies of selected archived project figures.
evidence/                Supporting data, original S05 results, figure provenance.

LOCAL BUILD (run inside the project directory)
pdflatex -interaction=nonstopmode -halt-on-error main.tex
bibtex main
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex

EVIDENCE AND STATUS
Source: NB-FLIP_Research_Handoff_2026-11-24, adjacent to this project.
The draft summarizes archived results; no simulations or renders were rerun.
The five core recommendation tests were run during project inspection and passed.
The S05 prospective comparison covers frame 68 only.
S01-S03 compressed-cache measurements and original rendering times are separate
batches. RAM/VRAM peaks and repeated-run confidence intervals were not measured.
The S05 web page's voxel-size display is known to be incorrect; measured output
VDB spacing is about 0.01125. See the draft's limitations.

Before final submission: complete metadata and related work, confirm required
format, add exact hardware descriptions by batch, and review the claims and figures.
The repository excludes generated PDF, auxiliary build files, and large simulation
caches. Compile main.tex to generate the report PDF; the current draft is nine pages.
