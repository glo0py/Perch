# Set up Google Maps and Places for Perch

Perch uses **Maps SDK for Android** for its map and **Places API (New)** through the Places Android SDK for cafe search, details, opening hours, and photos. Enable both in the same Google Cloud project. You do not need Maps JavaScript API or a Supabase Google OAuth provider for these features.

The old literal Google keys have been removed from Android source code. Both SDKs now use one setting in the root `local.properties` file. The existing Supabase public URL/key were moved to that file too; their values were preserved.

## How this differs from GPT

The OpenAI key stays in Supabase Edge Function Secrets; Android never receives it. Native Google Maps/Places SDKs run on the phone and require an Android API key there. Moving that key to Supabase and downloading it at runtime would still expose it to the phone.

`local.properties` prevents committing the key to source control. Gradle includes the Google key in the built APK, so protect it with **Android package/signing-certificate restrictions** and **API restrictions**. Do not put the OpenAI key or a Supabase backend secret in this file. [Google security guidance](https://developers.google.com/maps/api-security-best-practices).

## 1. Create the Google Cloud project and enable the services

1. Open [Google Cloud Console](https://console.cloud.google.com/).
2. Use the project selector to create a project named **Perch**, or select the Google Cloud project you want to own these APIs.
3. Link a billing account to that project. Google Maps Platform requires billing for this setup. Review the current [Maps billing documentation](https://developers.google.com/maps/documentation/android-sdk/usage-and-billing) and [Places billing documentation](https://developers.google.com/maps/documentation/places/android-sdk/usage-and-billing).
4. Open **APIs & Services > Library**, search for **Maps SDK for Android**, and enable it.
5. Enable **Places API (New)** too. Select the New API, not only a legacy Places entry.

Official setup: [Maps SDK](https://developers.google.com/maps/documentation/android-sdk/get-api-key), [Places SDK](https://developers.google.com/maps/documentation/places/android-sdk/get-api-key).

## 2. Get your debug signing fingerprint

In Android Studio's Terminal at `.`, run:

```powershell
.\gradlew.bat :app:signingReport
```

Look for **Variant: debug** and copy its **SHA1** line. It is a colon-separated certificate fingerprint, not an API key or password. Generate the fingerprint on the computer that will build the app.

## 3. Create and restrict one Android key

1. In your Google Cloud project, open **Google Maps Platform > Keys & Credentials** (or **APIs & Services > Credentials**).
2. Create an **API key**, named something like **Perch Android Debug**.
3. Set **Application restrictions** to **Android apps**.
4. Add the package **com.example.perch** and the **debug SHA-1** from step 2. Enter both; the project display name is not the Android package name.
5. Set **API restrictions** to **Restrict key** and allow only **Maps SDK for Android** and **Places API (New)**.
6. Save and copy the resulting API key. Enabling an API and allowing it in a key restriction are separate steps; do both.

One key can serve both SDKs when configured this way. Do not choose website/referrer or server-IP application restrictions for this Android SDK key. [Google's key setup](https://developers.google.com/maps/documentation/android-sdk/get-api-key).

For a release build, authorize its actual signing certificate. If distributing through Google Play App Signing, use the **app signing certificate** SHA-1 shown in Play Console; the upload certificate and local debug certificate are different. A separate restricted release key is useful for separating environments. Another development computer may also have a different debug certificate.

## 4. Put the key in local.properties

Open this file in a text editor:

```text
.\local.properties
```

Keep its existing `sdk.dir` line and the Supabase settings already moved there. Fill the empty Google setting:

```properties
GOOGLE_MAPS_API_KEY=PASTE_YOUR_RESTRICTED_ANDROID_KEY_HERE
```

Do not add quotes or Kotlin declarations. Do not paste this into `SupabaseConfig.kt`, `MainActivity.kt`, the manifest, or Supabase Secrets. The template `local.properties.example` shows the complete list of Android public settings without real credentials.

Gradle now does the wiring:

- It substitutes the key into the manifest's `com.google.android.geo.API_KEY` metadata for Maps.
- It generates `BuildConfig.GOOGLE_MAPS_API_KEY` for Places initialization.
- It generates `BuildConfig.SUPABASE_URL` and `BuildConfig.SUPABASE_PUBLISHABLE_KEY` for the existing Supabase wrapper.

For a CI build, set `PERCH_GOOGLE_MAPS_API_KEY`, `PERCH_SUPABASE_URL`, and `PERCH_SUPABASE_PUBLISHABLE_KEY` as environment variables. These override local properties. Do not edit generated BuildConfig files.

Without a configured Google key, debug builds can still compile, using `DEFAULT_API_KEY` as a Maps placeholder, and Places initialization is skipped. Map/search functionality requires the real restricted key. This is a build fallback, not a working Google credential.

## 5. Sync, rebuild, and test

1. In Android Studio, choose **File > Sync Project with Gradle Files**.
2. Build/install the app again. Changing local properties does not update an APK already installed on a device.
3. Run on an emulator/device with Google Play services, sign in to Perch, and allow location access when needed.
4. Open the map and confirm tiles appear.
5. Search for a cafe or city, open a cafe, and confirm details and photos load. These checks exercise Places separately from the map.
6. Allow a few minutes after enabling APIs or saving restrictions before treating a failed request as a code issue.

If it fails, inspect Logcat for Google Maps authorization or Places errors. Check billing, both enabled APIs, both API restrictions, the exact `com.example.perch` package, the correct SHA-1, and whether the key was included in a newly built APK. Do not remove application restrictions as a permanent fix.

Set billing alerts and appropriate API quotas in Google Cloud. A billing budget alert alone is not a spending cap. Restricting/deleting old keys must be done in the Google Cloud project that owns them; removing literals from this source does not revoke them or erase old repository history/APKs.

The Cloud project, billing account, and API key must still be configured in your Google account. No billing or credential creation was performed by the local code change.
