# Reagent Red Cell Selector

A browser-based tool for selecting three reagent red-cell donors against configurable antigen-profile requirements.

Open `index.html` in a modern browser. No installation or internet connection is required. Use **Export data** to save a workspace and **Import data** to restore its antigen order, donor pool, and requirements.

When served over HTTPS (for example, with GitHub Pages), the selector is installable as a Progressive Web App and works offline after the first successful visit.

## Workflow

1. Define the antigen columns.
2. Add donor identifiers and phenotype results.
3. Configure flexible positive, homozygous, and negative coverage across the three-cell set.
4. Optionally add exact requirements for Screen Cells I, II, and III under Advanced.
5. Run the selector and review valid assignments.

Phenotype values are represented as `0` (negative), `+` (positive), or `++` (homozygous).

## Important

The selection rules and terminology must be verified against the manufacturer's approved product specification and quality system before production use. This prototype does not replace required review, traceability, validation, or release controls.
