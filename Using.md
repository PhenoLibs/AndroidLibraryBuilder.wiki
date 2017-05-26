
To use Android Library you must do four things.

## Use Java Library
See [Using](https://github.com/PhenoLibs/JavaLibraryBuilder/wiki/Using) Java Library Wiki page.

## Get `.aar` File
Get `androidlibrary-release.aar` so that it is stored on your local filesystem.  If you clone the project and then build it, `androidlibrary-release.aar` will be in `androidlibrary/build/outputs/aar/`.

## Import
1. Select &ldquo;File&rdquo; | &ldquo;New&rdquo; | &ldquo;New Module...&rdquo;.
2. &ldquo;New Module&rdquo;: Select &ldquo;Import .JAR/.AAR Package&rdquo;.
3. &ldquo;File name:&rdquo; Browse to the file you got in the previous step.
4. &ldquo;Subproject name:&rdquo; I suggest you leave `androidlibrary-release` filled in.

## Add Dependency
1. Select &ldquo;File&rdquo; | &ldquo;Project Structure...&rdquo; | &ldquo;app&rdquo; | &ldquo;Depencencies&rdquo;.
2. Select &ldquo;+&rdquo; | &ldquo;3 Module Dependency&rdquo;.
3. Select the subproject name you designated in step four, above (e.g., &ldquo;:androidlibrary-release&rdquo;).
