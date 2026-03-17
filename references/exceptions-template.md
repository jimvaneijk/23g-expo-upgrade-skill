# Exceptions Template

Document project-specific exceptions to avoid re-discovering the same fixes.

## Exception: iOS Firebase Pod modular/static linking
- Symptom:
- Root cause:
- Resolution:
- Where applied:
- Verified on date:

### Preferred resolution pattern (captured)
Use `expo-build-properties` plugin config in `app.config.ts`:
- `ios.forceStaticLinking`: `RNFBApp`, `RNFBMessaging`, `RNFBRCTEventEmitter`
- `ios.extraPods` with `modular_headers: true` for:
  - `FirebaseCoreInternal`
  - `GoogleUtilities`
  - `FirebaseCore`
  - `FirebaseInstallations`

## Exception: <name>
- Symptom:
- Root cause:
- Resolution:
- Where applied:
- Verified on date:
