# UPPAAL Landing Gear

UPPAAL timed-automata models of the Landing Gear System case study (ABZ 2014, Boniol & Wiels).

## Contents

- `demo.xml`: the current model. Open it with UPPAAL 5.
- `demo_v2.xml`, `demo_v3.xml`, `demo_v4.xml`: earlier versions.
- `docs/documentation.tex`: documentation of the progress, the assumptions and every template.
- `docs/figures/`: one figure per template, generated from `demo.xml`.
- `docs/tools/uppaal2tikz.py`: the script that generates those figures.

## Regenerating the figures and the documentation

```sh
cd docs/figures
python3 ../tools/uppaal2tikz.py ../../demo.xml .
for f in [A-Z]*.tex; do pdflatex "$f"; done
cd ..
pdflatex documentation.tex && pdflatex documentation.tex
```
