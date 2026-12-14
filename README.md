# Cursor Rules for iOS & Swift

> `.cursor/rules` that force Cursor to write modern Swift — StoreKit 2, Swift Concurrency, SwiftUI best practices, and MVVM that actually scales.

<![License>](LICENSE) <!<Swift>> <!<Cursor>>

---

##  Free vs  Pro

| Rule Set | Free (this repo) | Pro ($59) |
|----------|------------------|-----------|
| Core Swift style rules |  |  |
| SwiftUI conventions |  |  |
| MVVM + protocol structure |  |  |
| Swift Concurrency (async/await) |  |  |
| Force-unwrap prevention |  |  |
| Error handling (typed throws) |  |  |
| Unit + UI test generation |  |  |
| StoreKit 2 (IAP / subscription) |  |  |
| AdMob / revenue rules |  |  |
| SwiftData / Core Data rules |  |  |
| HealthKit / WidgetKit rules |  |  |
| Privacy Manifest + ATT rules |  |  |
| CI/CD + Fastlane rules |  |  |
| Lifetime updates |  |  |

> **iOS Cursor Rules Pro** — $59
> 35+ rule files covering Swift 5.9, StoreKit 2, SwiftUI, and compliance.
> **<Get it on Gumroad →>**
>
> Also available in the **[All-Platforms Bundle — $99](link)** (Flutter + iOS + Android, save $78)

---

##  What This Fixes

Without rules, Cursor generates:
- `NSObject` + Combine hybrids from 2019
- Force unwraps (`!`) everywhere
- UIKit code when you asked for SwiftUI
- Completion handlers instead of `async/await`
- Missing `@MainActor` annotations
- StoreKit 1 receipt validation (deprecated)

With these rules, Cursor generates:
- Swift 5.9+ with strict concurrency
- `async/await` + `AsyncSequence` throughout
- SwiftUI with proper `@Observable` macros
- StoreKit 2 `Transaction` API
- MVVM with clean protocol boundaries
- Privacy Manifest compliant code

---

##  Installation (Free)

```bash
git clone https://github.com/yourname/ios-cursor-rules.git .cursor/rules
