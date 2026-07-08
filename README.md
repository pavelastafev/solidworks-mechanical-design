# SolidWorks Mechanical Design

A parametric mechanical assembly modelled in **SolidWorks**: ten individual parts, a
top-level assembly that mates them together, and the accompanying engineering
documentation (assembly drawing, part drawing and a bill of materials / specification).

This was a team coursework project; it is included here to show CAD and technical-drawing
skills alongside the software work in the rest of the portfolio.

## Contents

```
solidworks-mechanical-design/
├── parts/
│   ├── part_01.SLDPRT … part_10.SLDPRT   # individual modelled components
│   └── assembly.SLDASM                    # top-level assembly with mates
└── drawings/
    ├── assembly_drawing.pdf               # general assembly drawing
    ├── detail_drawing.pdf                 # dimensioned part drawing
    └── specification.pdf                  # bill of materials / specification
```

## Viewing

- **`.SLDPRT` / `.SLDASM`** open in SolidWorks. Open `assembly.SLDASM` to load the full
  assembly (keep the part files alongside it so references resolve).
- The **PDFs** in `drawings/` can be viewed without SolidWorks and show the drawings and
  specification directly.

## Notes

- The files were renamed to a clean, neutral scheme for this repository. SolidWorks stores
  some authoring metadata inside the binary part/assembly files themselves; that internal
  metadata can only be edited from within SolidWorks and has been left untouched.
- `.SLDPRT`/`.SLDASM` are binary formats, so GitHub shows them as downloadable files rather
  than rendering a diff.
