# CueStride legal site

Static, JavaScript-free Privacy Policy, Terms of Use, and Support pages for CueStride.

## Publish with GitHub Pages

1. Create a **public** GitHub repository named `cuestride-legal`.
2. Push this directory to the repository's `main` branch.
3. In repository **Settings → Pages**, select **Deploy from a branch**, then `main` and `/ (root)`.
4. Enable **Enforce HTTPS** when available.
5. Confirm these pages load without signing in:
   - `https://santosh430.github.io/cuestride-legal/privacy/`
   - `https://santosh430.github.io/cuestride-legal/terms/`
   - `https://santosh430.github.io/cuestride-legal/support/`

## Wire URLs into CueStride

Android user-level `~/.gradle/gradle.properties` or release CI:

```properties
CUESTRIDE_PRIVACY_URL=https://santosh430.github.io/cuestride-legal/privacy/
CUESTRIDE_TERMS_URL=https://santosh430.github.io/cuestride-legal/terms/
CUESTRIDE_SUPPORT_URL=https://santosh430.github.io/cuestride-legal/support/
```

iOS `iosApp/Configuration/Secrets.xcconfig` or release CI:

```xcconfig
CUESTRIDE_PRIVACY_URL = https://santosh430.github.io/cuestride-legal/privacy/
CUESTRIDE_TERMS_URL = https://santosh430.github.io/cuestride-legal/terms/
CUESTRIDE_SUPPORT_URL = https://santosh430.github.io/cuestride-legal/support/
```

## Owner checks before publishing

- Confirm `santoshbhatt2198@gmail.com` is the public support and privacy contact you want.
- Make sure the developer/provider identity used in the policies matches the developer identity shown on the store listings.
- Review the terms with qualified counsel, particularly the governing-law, liability, subscription, and lifetime-purchase language.
- Confirm the deployed billing gateway and hosting/email providers behave as described by the Privacy Policy.
- Complete App Store App Privacy and Google Play Data Safety declarations from the final release builds and SDKs.
- Update the policy before enabling any production analytics, advertising, crash reporting, cloud sync, accounts, or remote cloud relay.
