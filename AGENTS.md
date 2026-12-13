# Repository Guidelines

## Project Structure

This workspace currently contains only this guide. When adding the first implementation, follow the chosen framework’s standard layout. If it has no prescribed layout, use these directories as needed.

- `src/` holds application code grouped by feature.
- `tests/` mirrors the source layout so contributors can find related tests.
- `assets/` holds static files such as icons and images. Keep test fixtures under `tests/fixtures/`.

## Development and Verification

No build, run, or test commands are configured yet. From the workspace root, use PowerShell to check documentation changes.

- `Get-ChildItem -Force` lists root files, including hidden configuration files.
- `Get-Content -Raw .\AGENTS.md` displays the complete guide for review.

Preview Markdown before submitting changes. Check heading order, list formatting, and any relative links.

When introducing a toolchain, add the required versions and exact installation, local run, build, and test commands to `README.md`. Verify them from a clean checkout.

## Style and Naming

Use one top-level heading per Markdown document and descriptive section headings. Wrap commands, paths, and identifiers in backticks. Use two spaces for nested list indentation.

For source files, follow the language’s standard conventions. Include formatter and linter configuration with the first code change if those tools are adopted.

## Testing

No test framework or coverage threshold is configured. Name tests for observable behavior, such as `rejects_empty_input`, using the framework’s discovery rules. For bug fixes, verify that the regression test fails before the fix and passes afterward.

## Commits and Pull Requests

No Git history is available to establish a commit convention. Use short imperative subjects such as `Document local setup`. Keep each commit focused on one change.

Describe the change and its purpose, link related issues, and list the checks you ran. Include screenshots for visible interface changes.
