# MindSqueezer: store privacy answers

Answers for the App Store privacy labels and the Google Play Data safety form,
for MindSqueezer 1.0. The app itself collects nothing off the device; every entry
below comes from the Google Mobile Ads SDK (AdMob), per Google's disclosures:

- Android: https://developers.google.com/admob/android/privacy/play-data-disclosure
- iOS: https://developers.google.com/admob/ios/privacy/data-disclosure

Re-check both pages before each release that updates `google_mobile_ads`, and
whenever an SDK is added.

Privacy policy URL (both stores): https://redbun.xyz/mindsqueezer/privacy/

## App Store Connect: App Privacy

**Do you or your third-party partners collect data from this app?** Yes.

| Category | Data type | Purposes | Linked to the user | Used for tracking |
|---|---|---|---|---|
| Identifiers | Device ID | Third-Party Advertising, Analytics | No | Yes |
| Location | Coarse Location | Third-Party Advertising, Analytics | No | No |
| Usage Data | Product Interaction | Third-Party Advertising, Analytics | No | No |
| Usage Data | Advertising Data | Third-Party Advertising, Analytics | No | Yes |
| Diagnostics | Crash Data | Analytics | No | No |
| Diagnostics | Performance Data | Third-Party Advertising, Analytics | No | No |

- "Linked to the user" is No throughout: the app has no accounts and Google's data
  isn't tied to a real identity by the app.
- "Used for tracking" is Yes for the Device ID and Advertising Data because the app
  requests App Tracking Transparency, and with permission the IDFA is used to target
  and measure ads across other companies' apps. These two are a judgment call based
  on Google's wording; Apple's definitions are at
  https://developer.apple.com/app-store/app-privacy-details/.
- Do not tick anything for game progress, history or the random player ID: they
  never leave the device.

## Google Play Console: Data safety

**Does your app collect or share any of the required user data types?** Yes.
**Is all of the user data collected by your app encrypted in transit?** Yes (TLS).
**Do you provide a way for users to request that their data is deleted?** No: there
is no account and nothing is stored by us; on-device data goes with uninstall, and
the ad ID is reset from Android settings.

| Category | Data type | Collected | Shared | Ephemeral | Required or optional | Purposes |
|---|---|---|---|---|---|---|
| Location | Approximate location | Yes | Yes | No | Required | Advertising or marketing, Analytics, Fraud prevention, security, and compliance |
| App activity | App interactions | Yes | Yes | No | Required | Advertising or marketing, Analytics, Fraud prevention, security, and compliance |
| App info and performance | Crash logs | Yes | Yes | No | Required | Analytics |
| App info and performance | Diagnostics | Yes | Yes | No | Required | Analytics, Advertising or marketing |
| Device or other IDs | Device or other IDs | Yes | Yes | No | Required | Advertising or marketing, Analytics, Fraud prevention, security, and compliance |

- "Shared" is Yes because the data goes to Google, which uses it for its own
  advertising purposes, not only as our service provider.
- Approximate location comes from the IP address; the app requests no location
  permission.

Other Play Console declarations that follow from the same setup:

- **Advertising ID:** Yes, the app uses it (for Advertising or marketing, Analytics,
  Fraud prevention). The AdMob SDK adds the `AD_ID` permission.
- **Ads:** Yes, the app contains ads.
- **Target audience:** 13 and over, so the Families policy doesn't apply (matches the
  privacy policy and the PG ad rating).
