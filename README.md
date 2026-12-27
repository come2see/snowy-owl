# Snowy Owl

A native Android 2D counter. Tap **Add 1** to increase the count.

Package: `io.github.come2see.releasefixture.snowyowl`. Initial version: `0.1.0` (1).
Repository: https://github.com/come2see/snowy-owl (public).

Run `./scripts/build-release.sh` with JDK 17–23, Android SDK platform 35,
build-tools 36.0.0 and an external release signing configuration.
The script accepts `RELEASE_TEST_JAVA_HOME`, `RELEASE_TEST_ANDROID_HOME`
and `RELEASE_TEST_SIGNING_PROPERTIES`. The latter points to a Java properties
file with storeFile (absolute path), storePassword, keyAlias and keyPassword.
Keep signing material outside Git. APK: `app/build/outputs/apk/release/app-release.apk`.

The US release configuration is in `vibelab.yaml`. The local `assets/`
directory contains the listing icon, landscape and five runtime detail images.
Publishing media is not tracked in Git. The signed APK is distributed through
GitHub Releases under a tag matching its version name.
