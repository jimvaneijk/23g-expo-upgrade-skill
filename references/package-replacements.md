# Package Compatibility and Replacement Template

For each risky package, fill this block:

## Package: <name>
- Status: `unsupported` | `untested` | `unmaintained` | `breaking`
- Why risky now:
- Suggested replacement:
- Migration impact: `low` | `medium` | `high`
- Minimal migration steps:
1. 
2. 
3. 
- Validation steps:
1. 
2. 

---

## Example

## Package: react-native-push-notification
- Status: `unmaintained`
- Why risky now: New Architecture and current RN versions show compatibility risk and maintenance gap.
- Suggested replacement: `expo-notifications` (or RNFirebase Messaging depending backend constraints).
- Migration impact: `medium`
- Minimal migration steps:
1. Replace registration and token APIs.
2. Migrate listeners for foreground/background/open events.
3. Remove old package and clean native references.
- Validation steps:
1. Receive push in foreground and background.
2. Tap notification and verify deeplink navigation.
