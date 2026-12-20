# AGENTS.md — rules for AI agents working on Arinoa

Arinoa is an iOS beauty camera app (Swift, iOS 17+). The current target and bundle id still use the old name: `BeautyCam`, `com.arinoa.beautycam`, team `3T7MJA53W9`.
Build and device commands are in [CLAUDE.md](CLAUDE.md). These rules apply to every agent: Claude sessions on the Mac,
Claude cloud sessions, and any bot that dispatches work to them. The branch and release flow is the same as Kage Loop (shadow-player).

## Who works where

| Channel | Runs on | Can do |
|---|---|---|
| Yang on the Mac (`~/Code/arinoa`) | Mac | everything: generate the project, build, install on the iPhone |
| Yang on the Claude phone app, cloud session | Linux cloud container | edit code, push a branch, open a PR |
| Grok bot → `claude --remote "…"` | Linux cloud container | same as above; the session shows up in Yang's Claude app |
| Yang on the phone → Remote Control on the Mac's `arinoa` folder | Mac | everything, while the Mac is on |

Cloud containers have **no Xcode**: no `xcodegen`-then-`xcodebuild`, no device install, no XCUITest.
Building and device testing happen on the Mac (or in the CI build on GitHub Actions).

## Rules
- **GitHub is the single source of truth.** Work that isn't pushed doesn't exist. Push your branch before you stop.
- **Branches (Git Flow):** `develop` is the default branch; `main` holds only released versions. Work on `feature/…` or `bugfix/…`
  (agents may use `claude/…` / `codex/…`) branched from `develop`, and open a PR into `develop`. `release/X.Y.Z` and
  `hotfix/X.Y.Z` are described under Release flow. Never commit straight to `develop` or `main`.
- **Keep each PR small and on one topic**, and describe what changed and how you checked it.
- **Merging (solo project):** once CI is green, merge your own PR yourself, without waiting (`gh pr merge --merge`):
  `feature/*` / `bugfix/*` / `claude/*` / `codex/*` → `develop`. Don't merge when CI fails or hasn't run, when the PR
  has open questions for Yang, or when Yang asked to see it first. Still ask Yang first: starting a release, submitting
  for App Store review, deleting unmerged branches, changing secrets or the default branch, force-pushing.
- **Update the project table before you finish.** Local or cloud: if the session made a commit, PR, merge, release, verification result, or hit a blocker or needs Yang, update this project's row in `030-技能/项目总表.md` on the `main` branch of `liuyang19900520/robotlife` (commit straight to `main` there, no PR). Set 「最后更新」 to `YYYY-MM-DD HH:MM JST · 云端/本地 · <tool>`; the other rules are in that file. If you can't write to robotlife, paste the full replacement row in your final message.
- **Every push to `develop`, `release/**` or `hotfix/**` uploads a TestFlight build** (`.github/workflows/testflight.yml`; docs-only pushes are skipped).
  Uploading never submits for review. Don't run the TestFlight workflow by hand unless Yang asks.
- **`main` only holds versions already live on the App Store**, each tagged `vX.Y.Z`.
- **App Store review** goes through the `Submit for review` workflow (manual, `confirm=SUBMIT`). Only run it when
  Yang says so after testing the build in TestFlight.
- Release notes for each version live in `submissions/<version>/` (see `submissions/README.md`).
- Secrets live only in GitHub Secrets. Never commit keys, certificates, or personal data
  (`tools/screens/` and device logs contain personal photos and are gitignored).

## Project
- The Xcode project is generated with XcodeGen from `project.yml`. Edit `project.yml`, not the `.xcodeproj`, and run `xcodegen generate`.
- Build check: `xcodebuild -project BeautyCam.xcodeproj -scheme BeautyCam -destination 'generic/platform=iOS Simulator' build CODE_SIGNING_ALLOWED=NO`
- The CI build (`.github/workflows/build.yml`, runs on every push except docs-only) must pass before a PR is ready for review.

See `PLAN.md` for the current to-do list.

## Checks before a PR is ready
- On the Mac: `xcodegen generate`, then the build check above.
- In a cloud session: these can't run. Rely on the CI build result, say in the PR description and in the final message
  what was not verified, and list what Yang should test on the device.
- Camera, beauty effects, and anything visual are confirmed only by Yang's manual test on the phone.

## Release flow (Git Flow)
- `main` always equals the version live on the App Store; every commit on it is a release tagged `vX.Y.Z`.
  `develop` is the default branch, where work is integrated.
- Day-to-day: `feature/*` or `bugfix/*` (agents: `claude/*`, `codex/*`) from `develop` → PR into `develop`.
  Pushes to `develop` upload a TestFlight build for internal testing.
- Release: when Yang decides to ship, create `release/X.Y.Z` from `develop`, bump `MARKETING_VERSION` to X.Y.Z
  (a version that is already live can't take new uploads) and add `submissions/X.Y.Z/`. Pushes to `release/**`
  upload TestFlight builds. Only release fixes go on this branch.
- Yang verifies the build in TestFlight, then says "推送 App Store". Only then run `Submit for review` from the release
  branch (`confirm=SUBMIT`). The job uses the `app-store` environment, so GitHub asks Yang to approve the run.
- After Apple approves and the app is live: PR `release/X.Y.Z` → `main`, tag `vX.Y.Z` on `main`, then PR `main` → `develop`
  to bring the release changes back, and delete the release branch.
- Urgent fix for live users: `hotfix/X.Y.Z` from `main` (bump the patch version) → TestFlight → submit for review →
  PR into `main`, tag, then PR `main` → `develop`.
- Merges and tags in this flow are done by the agent once CI is green (see Rules). Only these wait for Yang: deciding to
  release, "推送 App Store" (submit for review, plus the `app-store` approval), and confirming the version is live.

## Grok bot: how to dispatch work

The Grok bot does not edit code itself. It starts Claude cloud sessions from its own computer, logged in to
Yang's Claude account, inside a clone of this repository:

```bash
claude --remote "<task>"
```

- **One task per session.** Split unrelated requests into separate sessions.
- **Write the task so it stands alone.** Include: the goal, the files or screen involved, what "done" looks like,
  and this line: *"Follow AGENTS.md: work on a new branch, push it, open a PR into develop, merge it when CI is green."*
- **Don't ask a session to** push straight to `develop`/`main`, run `Submit for review` or TestFlight, or touch secrets.
  These need Yang's explicit go-ahead, given by Yang directly, not relayed from another message.
- **Report back to Yang** with the PR link, a one-line summary, and what needs a device test.
- If a task needs the real camera or a device, tell Yang it must be checked on the Mac
  (`git fetch origin && git switch <branch>`, `xcodegen generate`, then build and install), or via Remote Control.

## Release signing (CI)

TestFlight uploads sign with one fixed Apple Distribution certificate and one
App Store provisioning profile for `com.arinoa.beautycam`, stored as repository
secrets. CI never creates certificates or profiles; letting it do so (automatic
signing with `-allowProvisioningUpdates` on fresh runners) minted a new
certificate per run and hit Apple's certificate cap.

| Secret | Content |
| --- | --- |
| `DIST_CERT_P12_BASE64` | base64 of the Apple Distribution certificate + private key exported as .p12 |
| `DIST_CERT_PASSWORD` | password of that .p12 |
| `PROVISIONING_PROFILE_BASE64` | base64 of the App Store profile (.mobileprovision) |

The profile expires after a year; renew it in the developer portal and update
`PROVISIONING_PROFILE_BASE64`. `allow_auto_signing` on the TestFlight workflow is
an emergency fallback only.
