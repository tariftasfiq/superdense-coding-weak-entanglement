# EEE 6516 report template

For the **midterm simulation assignment** (`assignment-report.tex`, individual,
at most 4 pages) and the **final project** (`project-report.tex`, groups of
2–3, at most 8 pages).

## Use

1. Upload this folder to Overleaf (New Project → Upload Project), or compile
   locally with pdfLaTeX (or LuaLaTeX) and **Biber**.
2. Fill in the details at the top of the `.tex` file (`\reporttitle`,
   `\addmember{Name}{Student ID}` for each member, `\reportpaper`, `\reportrepo`).
3. Write each section, deleting the blue *Template guidance* boxes as you go.
4. For submission, change `\usepackage[guidance]{eee6516report}` to
   `\usepackage[final]{eee6516report}`. This hides any remaining guidance.
5. Keep your references in `references.bib`; check every field against the
   publisher's page or Crossref. Never guess a DOI.

## Rules built into the template

- The **reproducibility statement** is required: repository, versions, seeds,
  and one command that regenerates every figure and number.
- The **contribution statement** (project) is required; it is used with the Q&A
  and peer assessment.
- The **generative-AI statement** is required. Course policy is *limited use*.
  The analytic prediction or derivation, the verification design and the
  interpretation of results are AI-free parts. AI help with coding,
  debugging or language must be declared, and you must be able to explain
  every line and number.
- Plot your own data. You may overlay values read from the paper (cited), but
  do not paste the paper's figures.

---
Copyright © 2026 Sajid Muhaimin Choudhury. All rights reserved.
