# Eye Blink Counter — Android Studio project

Native Android starter project that ports the visible feature set of the supplied Eye Blink Counter website.

## Included
- Front-camera blink detection using ML Kit eye-open probabilities.
- CameraX image analysis in a `LifecycleService` foreground camera service.
- Persistent foreground notification with Stop action.
- Session history stored locally.
- Daily blink and session totals.
- CSV history sharing.
- Configurable longest-gap, minimum-rate and maximum-rate reminders.
- 5/15/30-minute reminder snooze and clear.
- On-device frame processing; no video recording or upload code.

## Open in Android Studio
1. Unzip the project.
2. In Android Studio choose **Open** and select the `EyeBlinkCounter` folder.
3. Install/use JDK 17 and Android SDK Platform 35.
4. Allow Gradle sync to finish.
5. Connect an Android phone with USB debugging enabled, or use an emulator with a front camera.
6. Run the `app` configuration.
7. Grant Camera and Notifications permissions.
8. Press **Start background counting** while the app is visible. Then switch to another app. A persistent notification indicates active monitoring.

## Important limitations / validation
- This is a source project, not a prebuilt or device-tested APK. Build and test it on a physical phone before relying on it.
- Android 14+ requires camera foreground-service permissions and user-visible startup. The app deliberately starts monitoring only from the visible Activity.
- Some manufacturers (Xiaomi/Redmi, Oppo, Vivo, Samsung battery controls) may stop services aggressively. Allow the app to run unrestricted / disable battery optimization if the device offers that setting.
- ML Kit eye-open probabilities work best with a reasonably frontal, well-lit face. Blink thresholds and duration filters may need tuning for each device/user.
- The website source code was not supplied. This project reproduces the visible features from the website page, but it cannot guarantee pixel-perfect behavior or preserve hidden website logic.
- The camera service implementation should be validated on target Android versions and OEM devices. Google Play distribution also requires an appropriate foreground-service use-case declaration and prominent disclosure.
