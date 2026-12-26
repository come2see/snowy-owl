# Snowy Owl

A native Android 2D counter. Tap **Add 1** to increase the count.

Package: `io.github.come2see.releasefixture.snowyowl`. Initial version: `0.1.0` (1).
Repository: https://github.com/come2see/snowy-owl (private).

Run `./scripts/build-release.sh` with JDK 17–23, Android SDK platform 35,
build-tools 36.0.0 and an external release signing configuration.
The script accepts `RELEASE_TEST_JAVA_HOME`, `RELEASE_TEST_ANDROID_HOME`
and `RELEASE_TEST_SIGNING_PROPERTIES`. The latter points to a Java properties
file with storeFile (absolute path), storePassword, keyAlias and keyPassword.
Keep signing material outside Git. APK: `app/build/outputs/apk/release/app-release.apk`.

Start a new first-release flow from this checkout. It has no pre-existing
application ID, release manifest, tag or GitHub Release. The local `assets/`
directory contains listing artwork: icon.jpg, landscape.jpg and detail-01.jpg.
Tech stack: `native_android`. Sample release notes: Initial release of Snowy Owl.
