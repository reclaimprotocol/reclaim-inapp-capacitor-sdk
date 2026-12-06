# Migration

## 0.46.1

### Android

The bundled `org.reclaimprotocol:inapp_sdk` dependency is now `0.46.1`. It
requires your app to compile against Android API 37, which needs Android Gradle
Plugin (AGP) 9.1.1 or later and Gradle 9.5 or later.

1. In `android/variables.gradle`, set `compileSdkVersion = 37`.
2. In `android/build.gradle`, use AGP 9.1.1 or later, for example
   `classpath 'com.android.tools.build:gradle:9.3.1'`.
3. In `android/gradle/wrapper/gradle-wrapper.properties`, use Gradle 9.5 or
   later, for example `gradle-9.6.0-bin.zip`.
4. Capacitor 7 and this plugin apply the Kotlin Gradle plugin themselves. Add
   these lines to `android/gradle.properties` so AGP 9 doesn't also apply its
   built-in Kotlin:

   ```properties
   android.builtInKotlin=false
   android.newDsl=false
   ```

5. AGP 9 no longer accepts `getDefaultProguardFile('proguard-android.txt')`.
   In `android/app/build.gradle`, use `proguard-android-optimize.txt` instead.
6. If the build runs out of memory while transforming Flutter's libraries,
   set `android.enableJetifier=false` and raise `org.gradle.jvmargs`, for
   example to `-Xmx4g`.
7. Run `npx cap sync android` and build your Android project again.

### iOS

- The plugin requires the Reclaim iOS SDK 0.46.1 or later. Run
  `npx cap sync ios`; Xcode resolves the new version of the Swift package.
- Xcode 27 builds apps for iOS 15 and later. If your app's deployment target
  is iOS 14, raise it to 15.0.

## Swift Package Manager on iOS

The plugin and the Reclaim iOS SDK are now distributed only as Swift packages.
CocoaPods trunk is read-only, so the plugin no longer ships a podspec.

- If your iOS project uses CocoaPods, migrate it to Swift Package Manager with
  `npx cap spm-migration-assistant`, then finish the steps in Capacitor's
  [Swift Package Manager guide](https://capacitorjs.com/docs/ios/spm).
- Remove any `pod 'ReclaimInAppSdk'` override from your `Podfile`.
- Run `npx cap sync ios` and build your iOS project again.
- Refer: https://github.com/reclaimprotocol/reclaim-inapp-capacitor-sdk/blob/main/README.md#ios-setup

## 0.42.1

### Android

- The bundled `org.reclaimprotocol:inapp_sdk` dependency is now `0.42.1`. If you have pinned or overriden this dependency in your `build.gradle`, update it to `0.42.1`.
- Run an `npx cap sync` and build your android project again.

### iOS

- Make sure if you are using the latest versions of `ReclaimInAppSdk` cocoapod if you have overriden this dependency in your `Podfile`. Latest version on [cocoapods.org is 0.42.1](https://cocoapods.org/pods/ReclaimInAppSdk).
- Run a `pod install --repo-update`. If this fails for reasons related to the `ReclaimInAppSdk`, try running `pod update ReclaimInAppSdk`.
- Refer: https://github.com/reclaimprotocol/reclaim-inapp-capacitor-sdk/blob/main/README.md#ios-setup

## 0.7.0

### iOS

- Make sure if you are using the latest versions of `ReclaimInAppSdk` cocoapod if you have overriden this dependency in your `Podfile`. Latest version on [cocoapods.org is 0.7.0](https://cocoapods.org/pods/ReclaimInAppSdk).
- Run a `pod install --repo-update`. If this fails for reasons related to the `ReclaimInAppSdk`, try running `pod update ReclaimInAppSdk`.
- Refer: https://github.com/reclaimprotocol/reclaim-inapp-capacitor-sdk/blob/main/README.md#ios-setup

## 0.6.0

Note: Run an `npx cap sync` after completing migrations.

### Android

#### Update repository URL

- Remove version in `reclaimStorageUrl`
- With this change, repositories in your build.gradle or settings.gradle may look like this:

```diff
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.PREFER_SETTINGS)
    String flutterStorageUrl = System.env.FLUTTER_STORAGE_BASE_URL ?: "https://storage.googleapis.com"
-   String reclaimStorageUrl = System.env.RECLAIM_STORAGE_BASE_URL ?: "https://reclaim-inapp-sdk.s3.ap-south-1.amazonaws.com/android/0.3.0/repo"
+   String reclaimStorageUrl = System.env.RECLAIM_STORAGE_BASE_URL ?: "https://reclaim-inapp-sdk.s3.ap-south-1.amazonaws.com/android/repo"
    repositories {
        google()
        mavenCentral()
        maven {
            url "$reclaimStorageUrl"
        }
        maven {
            url "$flutterStorageUrl/download.flutter.io"
        }
    }
}
```

- Build your android project again
- Refer: https://github.com/reclaimprotocol/reclaim-inapp-capacitor-sdk/blob/main/README.md#android-setup

### iOS

- Make sure if you are using the latest versions of `ReclaimInAppSdk` cocoapod if you have overriden this dependency in your `Podfile`. Latest version on [cocoapods.org is 0.6.0](https://cocoapods.org/pods/ReclaimInAppSdk).
- Run a `pod install --repo-update`. If this fails for reasons related to the `ReclaimInAppSdk`, try running `pod update ReclaimInAppSdk`.
- Refer: https://github.com/reclaimprotocol/reclaim-inapp-capacitor-sdk/blob/main/README.md#ios-setup
