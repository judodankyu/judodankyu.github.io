# Contributing

Thank you for helping keep the grades and the grading pathway accurate.

## Corrections to the content

If a grade, technique name, video link or pathway detail does not match the official source, open an issue with the **Correction** template. Give the page, the item, what it says now, and a link to the source that shows the right version. Only evident errors are corrected; the IJF guide and the Kodokan are the reference.

## Changes to the code

1. Read [`AGENTS.md`](AGENTS.md) for the rules and checklist, and [`PRODUCT.md`](PRODUCT.md) for what the site must do. Record each content correction in `PRODUCT.md`, as `AGENTS.md` asks.
2. Install the tools and turn on the git hooks:

   ```sh
   bun install
   ```

   `bun install` also sets up the hooks in `.githooks/`, which check for sensitive data and run the typecheck before each commit.
3. Check your change:

   ```sh
   bun run typecheck
   bun run build
   bun run check
   ```

4. Open a pull request with the template filled in.

Keep each pull request to one change, and do not commit generated files from `dist/`.
