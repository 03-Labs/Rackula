# Rackula

Work on a task branch. Keep changes focused. Prefer existing files and avoid new documentation unless requested. Use the fork's configured remote. A push to main can deploy changed app inputs and a version tag can release production. Do not publish, tag or merge without explicit authorization.

## Development

- Start with [architecture](docs/ARCHITECTURE.md) for service boundaries and [the specification](docs/reference/SPEC.md) for the mounting model. Use carriers for sub-U devices except native half-U rail accessories in 10-inch RackMate racks.
- Use Svelte 5 runes, strict TypeScript, design tokens and existing bits-ui wrappers. Check component docs for changed APIs and use the Svelte autofixer when available. Keep debug logging under the relevant rackula namespace.
- Keep tracked code and tests within 1,000 lines per file. Split by responsibility. Delete unused code. Keep working migrations and their coverage.
- Use plain ASCII punctuation in user-facing copy, no emoji in documentation or headings, and no bold in lists. Avoid unrelated comments and formatting.
- Keep specs under docs/superpowers/specs/, plans in docs/plans/ and research in docs/research/. Use [the issue workflow](docs/reference/GITHUB-WORKFLOW.md) when working from an issue.

**Prior-release data is supported and tested:** Rackula has shipped releases that real users run with saved data. Reading data written by a prior release is a first-class, tested requirement. A schema change must be backward-compatible, or ship a migration plus a new fixture in the upgrade corpus (`src/tests/fixtures/upgrade-corpus/`). See the design at `docs/superpowers/specs/2026-06-17-upgrade-safety-harness-design.md`.

## Verification

Run `npm run check:file-lengths`, `npm run lint` and `npm run test:run`. Use `npm run test:e2e` for affected user flows and `npm run build` for builds. Follow [testing rules](docs/guides/TESTING.md). Write failing tests first for algorithms, edge cases, errors, user behavior and integrations. Use project factories. Avoid render-only tests, internal DOM structure, hardcoded colors, static data counts and duplicate schema assertions. Changes to the device catalog should not require test edits. Exact lengths for behavioral invariants need an explicit lint justification.

## Git and release

Use fix/ or feat/ issue branches and conventional type-prefixed commits. Include Co-Authored-By for AI assistance. Use the changelog and `scripts/next-version.sh` for vYY.M.MICRO app releases. Use SemVer independently for published packages. Increment the counter within the current month or reset to zero in a new month. Confirm the changelog and version before release. Check the fork's actual workflows. Do not wait for path-filtered deployments after documentation-only pushes.

## Review and Merge Gate

Every pull request must pass the repository's local verification commands and all applicable GitHub checks on the exact PR head. A reviewer who did not implement the change must cold-review the complete `main...HEAD` diff, record the reviewed SHA and verdict, and identify correctness, security, regression, test, compatibility, scope, and destructive-change risks.

Resolve or explicitly rebut every actionable finding and re-run affected verification after fixes. Use at least two independent reviewers for cross-cutting, compatibility, security-sensitive, or otherwise high-risk changes. Any subsequent commit invalidates the prior review verdict and human approval.

Repository-installed external review apps and vendor-specific review CLIs are not used as merge gates in this fork. Do not install or invoke them for that purpose. Optional review workflows may provide non-gating signal, but they do not replace the exact-head independent review.

### PR Workflow

1. Create a draft PR with `gh pr create --draft`.
2. Run the configured verification commands and record an independent review verdict for the exact PR head.
3. Monitor GitHub checks with `gh pr checks <number> --watch`.
4. Address review and CI findings, then re-run affected checks.
5. Obtain explicit human approval before merging into a shared branch.

**Important:** Never use `gh pr merge` without explicit human approval.
