# 23G Expo Upgrade Playbook

Deterministic skill/runbook for upgrading Expo apps to the latest stable SDK, validating New Architecture readiness, and producing a practical migration report.

## What this skill covers

- Expo SDK upgrade workflow
- New Architecture compatibility checks
- Package risk scan with replacement proposals
- Variant-aware config validation
- Final QA checklist output

Canonical workflow: [`SKILL.md`](./SKILL.md)

## Install (Codex)

1. Create the target skills folder (if it does not exist):

```bash
mkdir -p "$CODEX_HOME/skills/23g-expo-upgrade-playbook"
```

2. Copy this repository's skill files into that folder:

```bash
cp -R . "$CODEX_HOME/skills/23g-expo-upgrade-playbook"
```

3. Restart Codex (or start a new session) so the skill is reloaded.

## Install (Claude Code)

If you also want to use this with Claude Code:

1. Copy the `CLAUDE.md` content into your project's `AGENTS.md` (or include it via your standard Claude setup).
2. Keep `SKILL.md` and `references/` in the repo so the workflow and templates remain available.

## Usage

Ask Codex to run the playbook on an Expo project, for example:

```text
Use $23g-expo-upgrade-playbook to upgrade this Expo app.
```

If `$upgrading-expo` is available, run it first as baseline, then apply this playbook for project-specific exceptions and final checklist formatting.

## Required output contract

Every run should return:

1. Change summary
2. Risks ordered high to low
3. Package compatibility findings + replacements
4. Actionable QA checklist

## Project exception to preserve

Prefer declarative iOS Firebase fixes via `expo-build-properties`:

- `ios.forceStaticLinking`: `RNFBApp`, `RNFBMessaging`, `RNFBRCTEventEmitter`
- `ios.extraPods` with `modular_headers: true` for:
  - `FirebaseCoreInternal`
  - `GoogleUtilities`
  - `FirebaseCore`
  - `FirebaseInstallations`

Avoid legacy Podfile patch hacks when declarative config works.

## References

- [`references/qa-checklist-template.md`](./references/qa-checklist-template.md)
- [`references/package-replacements.md`](./references/package-replacements.md)
- [`references/exceptions-template.md`](./references/exceptions-template.md)
- [`references/runbook-template.md`](./references/runbook-template.md)
