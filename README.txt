NB-FLIP Independent Study Report -- editable LaTeX project

This is an English, two-column independent-study report using ACM's official
acmart class with the acmtog layout (also used for SIGGRAPH technical papers).
The documented nonacm option omits ACM publication and rights boilerplate.
This is a Rutgers course report, not a published or accepted ACM paper, and
the layout is not a Rutgers-mandated template.

LAYOUT SOURCE
ACM SIGGRAPH author instructions:
https://www.siggraph.org/preparing-your-content/author-instructions/
Class: acmart 2.22 (2026-11-24), obtained from CTAN.
https://ctan.org/pkg/acmart
The unmodified class and ACM-Reference-Format.bst are bundled so local and
Overleaf builds use the same version. Upstream source, license notices and
download provenance are preserved in vendor/acmart/.
The report uses author-year citations, comparison figures, and experiment tables.
Report-local overrides center the title, subtitle and author/affiliation block.

OVERLEAF AND GITHUB
Repository: https://github.com/IlluminatingFish/Independence-Study
This repository was created from the user's Overleaf project.
1. Open the linked project in Overleaf.
2. Open Integrations > GitHub (or Menu > GitHub in the old interface).
3. Choose Pull GitHub changes into Overleaf, then recompile.
4. Use main.tex as the main document and pdfLaTeX as the compiler.
5. Confirm the affiliation and fill in the supervisor in metadata.tex.
   The campus/city is intentionally unspecified; add it to main.tex if needed.
   The supervisor is not displayed on the title until their name is confirmed.
Author: Yuhan Li (given name: Yuhan; family name: Li).

GitHub synchronization is manual. A push to GitHub does not itself update
the Overleaf editor or prove that an Overleaf compile has succeeded.
See https://docs.overleaf.com/integrations-and-add-ons/git-integration-and-github-synchronization/github-synchronization

FILES
main.tex                 Document entry point and styling.
metadata.tex             Author metadata and supervisor placeholder.
acmart.cls               Official ACM document class, unmodified.
ACM-Reference-Format.bst  Official bibliography style, unmodified.
vendor/acmart/           Original template source and provenance.
sections/                Editable draft text, divided by topic.
references.bib           Verified starting bibliography; expand before submission.
figures/                 Render comparisons, node network, and liquid-matte figure.
figures/*_panels.tex     Cropped views with shared 8 pt / 7 pt LaTeX labels; original
                        bitmap sources are retained. Crop bounds and source hashes
                        are recorded in evidence/figure_layouts.json.
evidence/                Supporting measurements and figure provenance.
reading/                 English and Chinese plain-text reading copies of this draft.

THE ADVISOR IN THE PAPER
sections/advisor.tex describes polygon candidate selection, same-frame trial
renders, and the three recommendation roles. It reports recorded runs on frames
71, 79, and 80. Changes to the English manuscript belong in sections/.

LOCAL BUILD (run inside the project directory)
pdflatex -interaction=nonstopmode -halt-on-error main.tex
bibtex main
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex

EVIDENCE AND STATUS
The experimental results draw on the archived S01-S05 records. S05 includes
ten-frame anonymous clip ratings, subsequent mask and collision controls, and
three single-frame Advisor runs. The paper identifies which ratings changed
after unblinding. Independent evaluation of user benefit remains pending.
S01-S03 compressed-cache measurements and original rendering times are separate
batches. RAM/VRAM peaks and repeated-run confidence intervals were not measured.
The historical S05 frame-68 preview page misreported voxel size; the measured
Scale 0.75 grid spacing was about 0.01125.

Before final submission: complete metadata and related work, confirm required
format, add exact hardware descriptions by batch, and review the claims and figures.
The repository excludes generated PDF, auxiliary build files, and large simulation
caches. Compile main.tex to generate the report PDF.
