# Beneath Hollow Lane — Android (APK)

3D first-person horror game (Chapter I + Chapter II), phone version with touch controls.

## Build the APK with GitHub
1. Create a new GitHub repository and upload **everything in this folder** (keep the `.github` folder — it is hidden on some computers).
2. Go to the **Actions** tab. The workflow **Build APK** starts by itself on every push (or press **Run workflow**).
3. When it is green (about 5–8 minutes), open the run and download **BeneathHollowLane-apk** at the bottom.
4. Unzip it, copy `app-debug.apk` to your phone and install it (allow "install unknown apps").

## Files
- `www/index.html` — the whole game (phone build: touch controls ON).
- `www/three.min.js` — the 3D engine (three.js r128, MIT licence), bundled so the game works offline.
- `capacitor.config.json`, `package.json` — Capacitor settings (wraps the web game in an Android app).
- `.github/workflows/build-apk.yml` — builds the APK on GitHub.

## Phone controls
- Left thumb: joystick (walk). Right thumb: drag to look.
- ✋ : interact. Hold ✋ (or hold the dial) to crank the generator in Chapter II.
- RUN / CROUCH: toggles. NV: night vision (Chapter II). II: pause.

Fonts load from Google Fonts when online; offline the game uses fallback fonts.
