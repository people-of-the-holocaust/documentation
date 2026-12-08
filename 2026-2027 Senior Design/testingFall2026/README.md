# LaTeX Report Template

Reusable academic report template copied from `SysAd/final` and generalized for future assignments.

## Structure

- `main.tex`: document entry point and template metadata
- `core/`: shared packages, commands, title page, and table of contents
- `sections/`: starter section files
- `artifacts/`: generated build output from `latexmk`

## Use

1. Update `\doctitle`, `\studentname`, and `\courseinfo` in `main.tex`.
2. Replace the placeholder section text in `sections/`.
3. Build with `make`.

## Build Requirements

- LaTeX with `latexmk`

## Notes

- The template intentionally omits the original Marquette logo so it stays reusable across courses.
