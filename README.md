# Perch - Android class submission

Perch is a Kotlin / Jetpack Compose Android app for discovering cafes, saving
favorites, writing reviews, tracking study sessions, and using Coffee Cat AI.

## Open and run on another computer

1. Extract the ZIP and open this PerchApp folder in Android Studio (the folder
   containing settings.gradle.kts).
2. Use Android Studio's bundled compatible Gradle JDK. This project specifies
   Android Gradle Plugin 9.0.1 and Gradle 9.2.1; the wrapper is included.
3. Install Android SDK Platform 36 and accept any SDK/license prompts. Allow
   Gradle sync to download dependencies; the initial build needs internet access.
4. Let Android Studio create local.properties with this computer's sdk.dir.
   Copy the three settings from local.properties.example into that file and
   fill them with your configured service values. Keep the generated sdk.dir.
5. Follow GOOGLE_MAPS_SETUP.md for Google Maps/Places and supabase/SETUP.md for
   Supabase Auth, database/storage setup, and Coffee Cat deployment. For a fresh
   backend, use supabase/setup.sql and then supabase/verify_setup.sql.
6. Select an emulator with Google Play services or a compatible Android device
   running Android 7.0 / API 24 or later, then run the app module. Grant location
   permission when requested. Create an account; confirm email if required by
   your Supabase configuration.

## Service configuration

- GOOGLE_MAPS_API_KEY: Android key for the Maps/Places services used by this app.
  A different development computer normally has a different debug certificate.
  Run the signing report below and authorize that SHA-1 with package
  com.example.perch as described in GOOGLE_MAPS_SETUP.md.
- SUPABASE_URL and SUPABASE_PUBLISHABLE_KEY: public Android settings from the
  same configured Supabase project.
- OPENAI_API_KEY: configure only in Supabase Edge Function Secrets for Coffee
  Cat. The app calls the coffee-cat-curate backend function.

The archive contains configuration templates, not active credentials, a hosted
backend, existing user accounts, or uploaded database/storage data. The default
placeholders allow compilation but do not provide working login, maps, cafe
search, or cloud AI. Configure the services above to use those features. You
may connect to an existing configured backend if its owner provides access.

## Commands from this folder

Windows PowerShell:

```powershell
.\gradlew.bat :app:assembleDebug
.\gradlew.bat :app:testDebugUnitTest
.\gradlew.bat :app:signingReport
```

macOS / Linux:

```sh
chmod +x gradlew
./gradlew :app:assembleDebug
./gradlew :app:testDebugUnitTest
./gradlew :app:signingReport
```

A successful assembleDebug build produces app/build/outputs/apk/debug/app-debug.apk.
These commands are provided for the recipient; this packaging step did not
perform a fresh build or live service test.

## Included files

- app/src: application source, required images/video/resources, and tests.
- Gradle build files, dependency versions, and wrapper scripts/JAR.
- supabase: backend function source/tests, SQL schema, and setup/check scripts.
- Configuration examples and setup documentation; app/README.md maps the code.

Reports (PDF and Markdown), screenshots outside the app's resources, local
configuration/credentials, IDE settings, generated builds, caches, signing keys,
and repository history are intentionally omitted. Original project files were
left unchanged; documentation copies in this archive omit report references
and replace this computer's absolute project path with a portable relative path.
