# ASW YADI — build setup

Package: com.asw.yadi   •   Opens: https://aswapps.in/yadi/

## What you already have from me
- asw-yadi.jks ............ your signing key. **BACK IT UP. Never lose it.**
                           (Lose it = you can never update the app again.)
- ASW-YADI-KEYSTORE-INFO.txt ... password, alias, fingerprint.
- keystore-base64.txt ..... one long line, for GitHub secret KEYSTORE_B64.
- the source code (this folder / zip).

## Steps
1. On GitHub, create a NEW, EMPTY repo named: asw-yadi
   (do NOT tick "Add a README", .gitignore or licence — leave it empty).
2. Tell me when it exists — I push all the code into it for you.
3. In the repo: Settings > Secrets and variables > Actions > New repository secret.
   Add these FOUR secrets (names exactly as shown):
     KEYSTORE_B64      -> paste the whole line from keystore-base64.txt
     KEYSTORE_PASSWORD -> the password (in the INFO file)
     KEY_ALIAS         -> aswyadi
     KEY_PASSWORD      -> the same password
4. The build runs automatically on every push, and also from the Actions tab
   (Build ASW YADI APK > Run workflow).
5. When it finishes, download ASW-YADI.apk from the repo's Releases page,
   and install it on your phone (allow "install unknown apps").

The website already serves the matching assetlinks.json, so the app opens
full-screen with no browser address bar.
