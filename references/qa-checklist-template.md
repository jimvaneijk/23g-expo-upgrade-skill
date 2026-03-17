# QA Checklist Template (Post Upgrade)

## A) Config and variants
- [ ] Correct variant is resolved (`APP_VARIANT`) at runtime.
- [ ] App name/icon/splash match selected variant.
- [ ] `googleServicesFile` paths resolve for selected variant.
- [ ] Bundle identifiers / application IDs match expected values.

## B) Build system
- [ ] `npx expo-doctor` passes or has accepted exceptions only.
- [ ] Validation path chosen and documented: fast local (`prebuild`) or EAS-first.
- [ ] If using local quick path: `npx expo prebuild -p ios --clean` succeeds.
- [ ] If using local quick path: `npx expo prebuild -p android --clean` succeeds.
- [ ] If using EAS-first path: iOS EAS build succeeds for target profile.
- [ ] If using EAS-first path: Android EAS build succeeds for target profile.
- [ ] App boots from at least one validated artifact per platform (local build or EAS artifact).

## C) Firebase + notifications
- [ ] APNs entitlement exists (`aps-environment`) for iOS config.
- [ ] RNFirebase messaging token retrieval works on iOS.
- [ ] RNFirebase messaging token retrieval works on Android.
- [ ] Push open/deeplink flow is still functional.

## D) Critical app flows
- [ ] Auth/login flow.
- [ ] Navigation/tab/stack transitions.
- [ ] API-driven screens with loading/error states.
- [ ] Any payment/subscription/checkout flow.
- [ ] Any feature flagged as business-critical.

## E) Release readiness
- [ ] EAS presence checked (`eas.json` exists or was intentionally created).
- [ ] If EAS was missing, setup guidance was provided in English with Expo.dev links.
- [ ] If EAS existed, profiles were preserved/migrated without breaking current intent.
- [ ] If EAS did not exist, new profiles were created for release + non-production use.
- [ ] Variant-to-EAS profile mapping is documented and verified.
- [ ] Sentry upload policy is configured as intended for local/CI.
- [ ] New Architecture incompatible libs reviewed and accepted/replaced.
- [ ] Manual smoke test completed on at least one iOS and one Android target.
