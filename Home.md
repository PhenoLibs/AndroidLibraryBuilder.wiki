
Keep reading this page for an overview.  Jump to [Developing](Developing) to find out what you must do to further develop Android Library Builder and the Android Library.  Go to [Using](Using) to see how to use the Android Library from another Android project.

### Scaffolding
Android Library Builder is a minimal Android Phone and Tablet app.  It is the scaffolding used to build and test an [Android Library](https://developer.android.com/studio/projects/android-library.html) called Android Library.  The app also contains the library itself.  The builder part consists of one class, [`MainActivity`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/app/src/main/java/org/wheatgenetics/androidlibrarybuilder/MainActivity.java), inside the package `org.wheatgenetics.androidlibrarybuilder` inside the [module](https://developer.android.com/studio/projects/index.html#ApplicationModules) named `app`.

### Library
Android Library is the Android Library.  It provides of four features: [`Utils`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/androidlibrary/src/main/java/org/wheatgenetics/androidlibrary/Utils.java), [`ChangeLogAlertDialog`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/androidlibrary/src/main/java/org/wheatgenetics/changelog/ChangeLogAlertDialog.java), [`BarcodeScanner`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/androidlibrary/src/main/java/org/wheatgenetics/zxing/BarcodeScanner.java), and a [`SharedPreferences`](https://developer.android.com/reference/android/content/SharedPreferences.html) wrapper.  `Utils` is inside the package `org.wheatgenetics.androidlibrary`, `ChangeLogAlertDialog` is inside the package `org.wheatgenetics.changelog`, and `BarcodeScanner` is inside the package `org.wheatgenetics.zxing`.  The `SharedPreferences` wrapper is inside the `org.wheatgenetics.sharedpreferences` package.  All classes are inside the module named `androidlibrary`.

### `ChangeLogAlertDialog`
`ChangeLogAlertDialog` uses [`ChangeLog`](https://github.com/PhenoLibs/JavaLibraryBuilder/blob/master/javalib/src/main/java/org/wheatgenetics/changelog/ChangeLog.java).  This means Android Library Builder must use Java Library.  To see how, visit [Using](https://github.com/PhenoLibs/JavaLibraryBuilder/wiki/Using) in its Wiki.

### `BarcodeScanner`
`BarcodeScanner` is a thin wrapper around the impressive [Zebra Crossing project](https://github.com/zxing/zxing).

The `androidlibrary` module also has a `com.google.zxing.integration.android` package.  The name of this second package was specifically chosen to obviate the need to edit source files copied from the Zebra Crossing project: [`IntentIntegrator.java`](https://github.com/zxing/zxing/blob/master/android-integration/src/main/java/com/google/zxing/integration/android/IntentIntegrator.java) and [`IntentResult.java`](https://github.com/zxing/zxing/blob/master/android-integration/src/main/java/com/google/zxing/integration/android/IntentResult.java).  These classes are copied into the package as is and not edited at all.

Because `BarcodeScanner` serves as a wrapper, it and its package are all that need to be `import`ed by users of the library.  `com.google.zxing.integration.android` need not be surfaced to users of the library, nor do the classes inside of it need to be.  `org.wheatgenetics.androidlibrarybuilder` and `MainActivity` need not be surfaced nor can they be (they are not in the library -- only in the app).

`IntentIntegrator.java` and `IntentResult.java` themselves are wrappers around the [Barcode Scanner](https://play.google.com/store/apps/details?id=com.google.zxing.client.android) app.  They use the [Intent](https://developer.android.com/reference/android/content/Intent.html) mechanism to communicate with the app.  If the app is not installed the user will be prompted to install it.

Because Android Library contains everything in [ZXing Library](https://github.com/PhenoLibs/ZXingLibraryBuilder) using Android Library means there is no need to use ZXing Library.  You may want to not use Android Library and instead use ZXing Library if you just want `BarcodeScanner` without the other things that Android Library provides.

Android Library consists of not only the three classes described above but also two resources that can be used in your user interface.  They are the options menu named `camera_options_menu` and the options menu item named `cameraOptionsMenuItem`.  Both of them can be accessed by using the `org.wheatgenetics.androidlibrary.R` class.

### `SharedPreferences` Wrapper
The `SharedPreferences` wrapper is actually two wrappers: [`BaseSharedPreferences`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/androidlibrary/src/main/java/org/wheatgenetics/sharedpreferences/BaseSharedPreferences.java) and [`UpdateVersionSharedPreferences`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/androidlibrary/src/main/java/org/wheatgenetics/sharedpreferences/UpdateVersionSharedPreferences.java).  (You should use one or the other but not both.)  Although `BaseSharedPreferences` is abstract it has no abstract methods that *must* be overridden&mdash;it is abstract simply because by itself it does nothing useful.  `UpdateVersionSharedPreferences` descends from `BaseSharedPreferences` and adds the `updateVersion` `int` shared preference.
