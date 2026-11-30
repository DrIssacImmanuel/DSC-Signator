# Commit checks

Every `git commit` runs four free checks through [lefthook](https://github.com/evilmartians/lefthook). If any check fails, the commit is blocked and the output says why.

| Check | Licence | What it catches | When it runs |
| --- | --- | --- | --- |
| [gitleaks](https://github.com/gitleaks/gitleaks) | MIT | API keys, tokens and passwords in the staged changes | Always |
| [knip](https://knip.dev) | ISC | Dead code, unused files and unused dependencies in JavaScript/TypeScript | Only once the repo has a `package.json` |
| [jscpd](https://github.com/kucherenko/jscpd) | MIT | Copy-pasted code blocks (Swift, Kotlin, Java, JS/TS, Python, CSS) | Always; passes when there is no code yet |
| [osv-scanner](https://github.com/google/osv-scanner) | Apache-2.0 | Dependencies with known vulnerabilities, checked against the OSV database | Always; passes when there are no lockfiles yet |

The config is in `lefthook.yml` (the hook) and `.jscpd.json` (duplicate detection: any repeated block of 50 or more tokens fails).

## How a commit flows

Symbols follow ISO 5807: rounded ends are start and end, rectangles are processes, diamonds are decisions.

```mermaid
flowchart TD
    A([git commit]) --> B[lefthook starts the four checks in parallel]
    B --> G[gitleaks scans staged changes]
    B --> K{package.json exists?}
    K -- No --> K0[knip skipped]
    K -- Yes --> K1[knip scans for dead code]
    B --> J[jscpd scans code for duplicates]
    B --> O{lockfile or manifest found?}
    O -- No --> O0[osv-scanner skipped]
    O -- Yes --> O1[osv-scanner checks dependencies]
    G --> R{Any check failed?}
    K0 --> R
    K1 --> R
    J --> R
    O0 --> R
    O1 --> R
    R -- Yes --> X([Commit blocked: fix, re-stage, commit again])
    R -- No --> Y([Commit recorded])
```

## One-time setup on each machine

1. Install the tools.
   - **Windows (Scoop):** `scoop install gitleaks osv-scanner lefthook`
   - **macOS (Homebrew):** `brew install gitleaks osv-scanner lefthook`
   - **Any OS with Go:** `go install github.com/zricethezav/gitleaks/v8@latest` and `go install github.com/google/osv-scanner/v2/cmd/osv-scanner@latest`; lefthook also installs with `npm install -g lefthook`.
   - **Node.js** must be on the PATH: knip and jscpd run through `npx`, which downloads them on first use.
   - On Windows, lefthook runs the checks with the `sh` that comes with Git for Windows.
2. In the repo root, run `lefthook install`. This writes the hook into `.git/hooks/`. Repeat it after a fresh clone.
3. Check it works: `lefthook run pre-commit`.

If gitleaks or osv-scanner is missing, its check fails with "command not found" and blocks the commit. That is deliberate: a missing secret scanner should not pass silently.

## When a check fails

- **gitleaks:** unstage the secret and move it to an ignored file or the OS keychain. If it was ever pushed, rotate the key, because it is in the history. For a false positive, add the fingerprint gitleaks prints to a `.gitleaksignore` file.
- **knip:** delete the unused file, export or dependency, or list it in a `knip.json` if it is used in a way knip cannot see.
- **jscpd:** move the repeated block into a shared function. To exclude generated code, add its path to `ignore` in `.jscpd.json`.
- **osv-scanner:** upgrade the dependency. If no fixed version exists and you have checked the risk, record the vulnerability ID with a reason in `osv-scanner.toml`.

## Limits

- `git commit --no-verify` skips every check. The hook protects against accidents, not against bypassing it on purpose. The backstop is the **Commit checks** GitHub Actions workflow (`.github/workflows/commit-checks.yml`), which runs the same four tools on every push to any branch. Its gitleaks job scans the full history, so it also catches secrets committed before the hook existed.
- osv-scanner needs internet access to query the OSV database.
