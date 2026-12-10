# wolo-app-droid
Wolo Code app's Android app

Webapp: https://wolo.codes
About: https://wolo.codes/about
Google Play Store: https://play.google.com/store/apps/details?id=codes.wolo.droid

## Android release signing

Use Android Studio's **Generate Signed Bundle / APK** with the upload key, or
supply all four environment variables to sign a release in Gradle:

- `WOLO_SIGNING_STORE_FILE`
- `WOLO_SIGNING_STORE_PASSWORD`
- `WOLO_SIGNING_KEY_ALIAS`
- `WOLO_SIGNING_KEY_PASSWORD`

Keep the upload keystore outside the repository and inject passwords through a
local secret store or CI secrets. Without these variables, Gradle does not sign
the release automatically. Google Play manages the app-signing key separately.
