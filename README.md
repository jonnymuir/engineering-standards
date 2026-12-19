# Engineering standards

How the repos in this estate are built to be safe, secure and simple, and the tooling that holds
them to it. It doubles as a playbook for a small, surgical, AI-native team: how to set up any
repository so that a few people and many agents can build in it together without the quality
drifting.

| | |
|---|---|
| [STANDARDS.md](STANDARDS.md) | The handbook: security, simplicity, testing, change flow, docs, writing style, agent guidance |
| [playbook/](playbook/README.md) | The AI-native repo playbook: why each rule exists and how to work by it. Quality, product, the agent harness, guardrails, testing, diagnosis, change flow, working with agents, contributing upstream, checklists |
| [docs/tools/](docs/tools/README.md) | One guide per tool: CodeQL, Zizmor, supply-chain gates, secret scanning, ZAP, CodeScene, code budgets, k6, Playwright and Storybook, doc links, Trusted Publishing, branch protection |
| [template/](template/) | The files a repo starts with: build settings, workflows, policy scripts, Dependabot, ZAP rules, `SECURITY.md`, a `CLAUDE.md` skeleton |
| [scripts/](scripts/) | `adopt.sh` copies the template into a repo; `apply-ruleset.sh` protects `main` |
| [plugin/](plugin/) | A Claude Code plugin with `/release` and the `standards-review` skill |

Shared CI workflows (vulnerability gate, dependency review, secret scan, CodeQL, Zizmor, ZAP) live in
[`jonnymuir/ci-security`](https://github.com/jonnymuir/ci-security), which repos pin by commit.
This repo holds the rules and the starting files; `ci-security` holds the reusable checks.

## Adopting

For a new repo, or an existing one being brought up to standard:

1. **Copy the template.** Existing files are never overwritten; the script lists what it skipped,
   so you can compare those by hand.

   ```sh
   scripts/adopt.sh ~/Documents/Projects/MyRepo MyRepo
   ```

2. **Fill in the placeholders** in `CLAUDE.md` (what the repo is, its projects, its Releasing
   section) and `SECURITY.md` (scope).
3. **Edit the workflows** for the repo: the solution and project paths in `ci.yml`, `security.yml`,
   `dast.yml` and `perf.yml`, any client `node-build` directories, and an npm entry per client in
   `dependabot.yml`. Delete `perf.yml` and `tests/perf/` if the repo has no app to load.
4. **One-time GitHub setup:**

   ```sh
   gh api -X PATCH repos/OWNER/REPO/code-scanning/default-setup -f state=not-configured
   gh api -X PUT repos/OWNER/REPO/vulnerability-alerts    # dependency graph, needed by dependency review
   gh secret set CS_ACCESS_TOKEN --repo OWNER/REPO        # CodeScene
   gh api -X PATCH repos/OWNER/REPO -F delete_branch_on_merge=true
   ```

   Turn on private vulnerability reporting under Settings, Security.
5. **Open the adoption PR** and let every workflow run once.
6. **Protect `main`** with the checks that reported on that PR:

   ```sh
   scripts/apply-ruleset.sh OWNER/REPO "security / security-all" all zizmor CodeQL
   ```

   Add `baseline / DAST baseline` once `.zap/rules.tsv` is triaged and `fail-action: true`.
7. **Install the plugin** in Claude Code:

   ```text
   /plugin marketplace add jonnymuir/engineering-standards
   /plugin install engineering-standards@jonnymuir-standards
   ```

## Where each repo stands

| Practice | Umbraco.Prism | Wayfinder | Wayfinder.Umbraco | ServiceDesignCompanion | ProcessSandbox |
|---|---|---|---|---|---|
| `ci-security` v1.4.0 (SAST, supply chain, secret scan) | ✅ | ✅ | ✅ | ✅ | ✅ |
| ZAP baseline | ✅ | ✅ (with signed-in leg) | ✅ | ✅ (advisory until it has content) | ✅ (COM demo host, advisory until triaged) |
| Ruleset on `main` | ✅ | ✅ | ✅ | ✅ | ❌ (until its checks have reported) |
| CodeScene delta | ✅ | ✅ | ✅ | ✅ | ✅ |
| `TreatWarningsAsErrors` and analysers | ✅ (logging baseline) | ✅ | ✅ | ✅ | ✅ (analyser baseline) |
| Size and complexity budgets | ✅ | ✅ | ✅ | ✅ | ✅ |
| k6 performance tripwire | ✅ | ✅ | ✅ | ❌ (until it has content) | n/a (a library) |
| `CLAUDE.md` links to `STANDARDS.md` | ✅ | ✅ | ✅ | ✅ | ✅ |
| `/release` from the plugin | ✅ | ✅ | ✅ | n/a (no releases yet) | ✅ (Trusted Publishing from a tag) |

`ci-security` and this repo gate themselves with `self-check.yml` and protect `main` the same way.

## Known gaps

- **ProcessSandbox's analyser baseline:** findings that predate its analysers, mostly public API shape
  (naming, exception types, P/Invoke marshalling) on published packages. They go at the next major version; the
  baseline only shrinks.

- **Prism's logging baseline:** 44 files whose log calls predate `[LoggerMessage]`. They convert as
  the files are touched; the baseline only shrinks.
- **Firebase installation IDs:** Prism still sends FCM registration tokens, which FirebaseAdmin marks
  obsolete. Moving to installation IDs changes what the apps send and needs device testing.
