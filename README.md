# FORGE

Review a coding agent’s changes before they reach your main checkout. FORGE gives each task a separate Git working copy, shows what the agent wants to do, and records the checks for the exact version you approve.

[Build and run the walkthrough](#run-a-local-mission-on-windows) · [See the verification record](#verification) · [Read the security boundaries](docs/SECURITY.md)

![FORGE native desktop app showing a successful required check and its acceptance criterion on a scripted mission](docs/media/verification.png)

## Run a local mission on Windows

**Before you start:** Install Git, Node.js 22.12 or later on a supported release, Microsoft Edge WebView2, and the Rust MSVC toolchain with Visual Studio C++ Build Tools and a Windows SDK. The demo builds from source; it does not require an AI account or an API key.

```powershell
git clone https://github.com/somsom786/forge.git
cd forge
npm ci
npm run build:engine
npm run tauri -w forge-desktop -- build --debug --no-bundle
.\apps\desktop\src-tauri\target\debug\forge-desktop.exe
```

The **FORGE** desktop window should open. Use a throwaway Git project with at least one commit. If you don’t have one, run the commands below in another PowerShell window.

<details>
<summary>Create a throwaway Git project</summary>

```powershell
$demo = Join-Path $env:TEMP ('forge-demo-' + [guid]::NewGuid().ToString('N'))
git init -b main $demo
Set-Content -LiteralPath (Join-Path $demo 'README.md') -Value '# Demo'
git -C $demo add README.md
git -C $demo -c user.name='FORGE demo' -c user.email='demo@example.invalid' commit -m 'Initial demo commit'
Write-Output $demo
```

The last line prints the folder to choose in **Projects**. These commands do not change your Git identity.

</details>

1. In **Projects**, add the throwaway repository. In **Missions**, make a task to add a short note and choose **Scripted test agent**.
2. Approve the proposed write and open **Changes**. You should see a new `FORGE_TEST.md` in the task’s working copy.
3. Review the change and merge it into the throwaway checkout. The note should now be there. The [recorded verification](#verification) also checked that the file existed before merge. See the [walkthrough test source](tools/e2e/mission-flow.mjs) for the exact check.

**Limit:** Separate Git working copies keep changes apart; they do not sandbox shell commands. Approved commands run with your permissions. This is a local Windows demo, not a production or live-provider test.

<details>
<summary>Features and architecture</summary>

## What it does

- **Missions** create isolated Git worktrees, stream agent activity, and put tool approvals and changed files alongside the task.
- **Contracts and verification** connect acceptance criteria to required checks. Reviewers can inspect the output and see whether it still applies to the current diff.
- **Proof Packs** record the reviewed changes, check results and review decisions. Approved changes can be merged into a clean local checkout.
- **Project knowledge and Harness Studio** let reviewers verify notes for future missions, preview project instruction changes and roll them back.

## Architecture

The React and TypeScript app calls a Tauri/Rust core. Rust owns mission state, approval decisions, SQLite records and Git operations. A Node engine translates provider events and tool requests into a JSON Lines protocol used by the core.

```mermaid
flowchart LR
  Reviewer["React review workspace"] <-->|"Tauri IPC"| Core["Rust mission core"]
  Core --> Worktree["Git worktree"]
  Core --> Evidence["SQLite and evidence files"]
  Core <-->|"JSON Lines over stdio"| Engine["Node provider bridge"]
  Engine <--> Provider["Agent adapter"]
```

</details>

## Verification

```powershell
npm run typecheck
npm run build:engine
npm test
npm run test -w forge-desktop
```

| Layer | Local result |
| --- | --- |
| Node provider bridge | 52 tests passed |
| Rust core | 295 tests passed, six live-provider tests ignored |
| React desktop UI | 100 tests passed |
| Native WebView2 workflows | Mission approval, diff, real check, local merge and Proof Pack. Knowledge verification and injection. Harness preview, save, rollback and template dry run. |

The native workflow used a disposable Git repository and the scripted provider. A Node check verified that the note existed in the mission worktree. FORGE recorded evidence for that revision and merged the approved file back to the disposable checkout. Coverage here is functional. No throughput or provider-performance benchmark was run.

<details>
<summary>Proof Pack after local merge</summary>

![FORGE Proof Pack for the merged scripted mission, with its outcome and evidence](docs/media/proof-pack.png)

</details>

## Status and limits

FORGE is an experimental single-user desktop app. An approved shell command runs with the user's privileges. Worktrees isolate Git changes, and shell approval still requires human review. Live providers have separate requirements and were outside this run. Installer packaging and macOS/Linux runtime behavior were outside this verification.

See [architecture](docs/ARCHITECTURE.md), [security boundaries](docs/SECURITY.md) and the [roadmap](docs/ROADMAP.md). The repository currently has no top-level license file.


---

## Role, Contribution & Practical Applications

- **Project type:** Independent desktop developer-tooling prototype — not a paid client engagement or OS-level shell sandbox.
- **Role & contribution:** Rayn Hasan owned product scope, approval workflow design, safety boundary documentation, review criteria, and verification notes. Code implementation used modern AI-assisted coding workflows.
- **Practical applications:** Demonstrates Git worktree internals, acceptance-criteria-driven QA, and human-in-the-loop review gates relevant to developer-tooling, QA automation, and safe AI-workflow engineering.
