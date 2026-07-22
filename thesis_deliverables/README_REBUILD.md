# Inheriting Hardware Without the System - Thesis Deliverables

## Contents
- `Thesis_Full_Proof.pdf`     - compiled full thesis, MIT format (213 pp)
- `Thesis_Full.docx`          - combined Word document (tables rebuilt natively)
- `Thesis_Full_Continuous.md` - combined single-file Markdown source
- `build_all.py`              - master build: PDF + docx + tex, self-checked
- `build.py`                  - PDF/LaTeX build stage
- `build_fig41.py`            - regenerates Figure 4.1
- `_reference.docx`           - pandoc reference template for docx styling
- `docx/`  - 01_Abstract ... 15_References (per-section Word)
- `md/`    - 01_Abstract ... 15_References (per-section Markdown, canonical sources)
- `tex/`   - section .tex (chapters 1-6, appendices a-g, abstract, acknowledgments,
             list_of_acronyms, main, Thesis_Full_Continuous), mitthesis.cls,
             references.bib, main.bbl, and all figure PNGs

## Rebuild
Requirements: pandoc, a LaTeX engine (xelatex/pdflatex), biber, python3 + python-docx.
Run from the directory holding the canonical `*_Full_v*.md` sources:
    python3 build_all.py
This regenerates the PDF, all docx (tables rebuilt from scratch in python-docx),
and the tex tree, with assertion gates for captions, overfull boxes, float
references, and docx table-column integrity.
