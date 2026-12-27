# REALISTIC AI STUDIO — Android starter v0.1.0

A native Android starter project using Kotlin and Jetpack Compose.

## Included in this first version
- Professional dark AI-studio dashboard
- Bottom navigation: Home, Create, Tools, Projects
- Text-to-video prompt workspace
- Local storyboard generation from a text prompt
- Local prompt-project saving with SharedPreferences
- Android video picker for selecting a local video
- Clear roadmap placeholders for future media engines

## Not included yet
This is a working UI and prompt-planning MVP, not a generative video engine.
It does not yet render AI videos, transcribe speech, extract audio, perform lip-sync,
or export edited videos. Those require separate local engines or model integrations.

## Build an APK
1. Install Android Studio on a computer.
2. Open this folder as an existing project.
3. Allow Gradle sync and install the Android SDK platform 35 if prompted.
4. Choose Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Find the debug APK under `app/build/outputs/apk/debug/`.

Requirements:
- Android Studio with JDK 17
- Android SDK 35
- Internet for the first Gradle dependency download

## Next engineering milestones
1. Add Media3/FFmpeg-based local media processing after validating device compatibility and licensing.
2. Add speech recognition and text-to-speech with downloadable open models.
3. Add image-to-video and text-to-video model adapters where the Android device can run them.
4. Add timeline editing, export presets, project database and background job handling.

## License note
This starter contains original application code. Before distributing a build, review the licenses
of every third-party library and AI model added later.
