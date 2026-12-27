# AGENTS.md — Engineering, Co-Maintainer & AI Contributor Guidelines

Welcome to the **TotalDrop Homebrew / Linuxbrew Tap** (`https://github.com/totaldrop-app/homebrew-tap`).
Every human engineer and AI coding agent working in this repository MUST follow
these rules without exception:

1. **Co-Maintainers & Mandatory Mutual Review ([`GOVERNANCE.md`](https://github.com/totaldrop-app/.github/blob/main/GOVERNANCE.md)):**
   - The two Core Maintainers of TotalDrop are **Ozan (`@ozdil`)** and **Sadık (`@sadikkuzu`)**.
   - **NEVER push directly to `main`.** Direct pushes, force-pushes, and self-merges
     are forbidden (`main`, `main review`, and `release tags` rulesets enforce linear
     rebase merges).
   - Every change MUST start from an English GitHub Issue, run on a short-lived
     topic branch, open an English Pull Request requesting the co-maintainer,
     pass the `CI` status check, and obtain explicit `APPROVED` review before
     rebase-merging.

2. **100% English on GitHub ([`ADR 0019`](https://github.com/totaldrop-app/totaldrop/blob/main/docs/kararlar/0019-english-by-default.md)):**
   - Write all formulas, comments, commits, branch names, issues, PRs, workflows,
     and documentation in **English**.

3. **Formula Integrity & Provenance:**
   - Every formula in `Formula/*.rb` MUST reference official TotalDrop GitHub
     Releases, pin exact 64-hex `sha256` digests verified against `SHA256SUMS`
     and `.sigstore.json` build provenance, and never disable TLS or checksum
     verification.
   - Never commit signing keys, tokens, or `.gitleaksignore`.

4. **CI & SPDX Requirements:**
   - Pin every external GitHub Action in `.github/workflows/*.yml` to a full
     40-hex commit SHA with a version comment and keep `persist-credentials: false`.
   - Include `SPDX-FileCopyrightText` and `SPDX-License-Identifier: GPL-3.0-or-later`
     in the top 6 lines of every new workflow, script, and formula file.
