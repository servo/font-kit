---
name: Bug report
about: Report a problem with font-kit
---

## Environment

- Operating system and version:
- font-kit version or commit:
- Rust version (`rustc -Vv`):
- Enabled Cargo features or custom font source/loader, if applicable:

## Steps to reproduce

Please include a minimal code sample or the exact command and failing test
name. For font-specific problems, include the font name and version.

## Expected behavior

## Actual behavior

Please include any relevant error messages.

<!--
If a test fails locally, check the fonts installed on your machine. Some
tests depend on specific system fonts and are designed for the environments
set up in CI. For example, the Linux CI job installs the Microsoft core
fonts. See .github/workflows/ci.yml for the setup on each platform.
-->
