# 23G Expo Upgrade Playbook (Claude Code)

Use this repository as a deterministic runbook when upgrading Expo apps.

## Invocation intent

Use this playbook when a project needs:

-   upgrade to latest Expo SDK,
-   New Architecture compatibility checks,
-   package risk scan and replacement proposals,
-   variant-aware config validation,
-   final QA checklist output.

## Required output

Always return:

1. Change summary.
2. Risks ordered high to low.
3. Package compatibility findings and replacements.
4. Actionable QA checklist.

## Workflow source

Follow `SKILL.md` as the canonical procedure.
Use templates in `references/` for exceptions, package replacements, runbook logging, and QA checklist output.
When EAS is missing, explain setup steps in English and include Expo.dev documentation links.

## Composition with existing skill

If `$upgrading-expo` exists in the environment, run that workflow first as baseline.
Then apply this playbook for project exceptions, variant handling, replacement proposals, and final checklist formatting.

## Project exception to preserve

Prefer declarative iOS Firebase fix via `expo-build-properties`:

-   `ios.forceStaticLinking`: `RNFBApp`, `RNFBMessaging`, `RNFBRCTEventEmitter`
-   `ios.extraPods` with `modular_headers: true` for:
    -   `FirebaseCoreInternal`
    -   `GoogleUtilities`
    -   `FirebaseCore`
    -   `FirebaseInstallations`

Avoid legacy Podfile patch hacks when this config works.
