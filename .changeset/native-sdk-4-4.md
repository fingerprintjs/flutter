---
"fingerprint_flutter": minor
---

Android and iOS: use native Fingerprint SDK 4.4.x. On iOS, server error codes the native SDK does not know are now passed through with their message and event ID instead of becoming `unknown_error`.

CocoaPods trunk is read-only, so CocoaPods apps must add `pod 'Fingerprint-iOS', :podspec => 'https://raw.githubusercontent.com/fingerprintjs/fingerprint-ios/4.4.0/Fingerprint-iOS.podspec'` to the `Runner` target in `ios/Podfile`. Swift Package Manager apps need no change.
