Requirement: Android Studio 3.6

***

1. Download OpenCV - 3.4.9 for Android
2. Unpack the data
3. Android Studio -> File -> New -> Import Module
4. Add path .../OpenCV-android-sdk/sdk/java
5. Click "Next" -> "Finish"
6. Build
7. If error -> Remove minSdkVersion and sync project -> "Do Refactor"
8. Delete `<uses-sdk android:targetSdkVersion="21" />` in `openCVLibrary349/manifests/AndroidManifest.xml`
9. Android Studio -> File -> Project Structure... -> Dependencies -> Add Dependencies -> 3 Module Dependencies
10. Select `app` -> Add `openCVLibrary349` -> Apply
11. Open `Gradle Scripts/build.gradle(Module: openCVLibrary349)`
12. Change `compileSdkVersion 29`, `minSdkVersion 24`, `targetSdkVersion 29` -> Sync Now
13. Rightklick `app` -> New -> Folder -> JNI Folder 
14. Select `Change Folder Location`
15. Add to New Folder Location: `src/main/jniLibs/` -> "Finish"
16. Copy all Folder from OpenCV-android-sdk/sdk/native/libs
17. Paste to project to directory `.../ar-sudoku/app/src/main/jniLibs`