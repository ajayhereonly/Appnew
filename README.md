# ParikshaPrep Pro Android build

This repository contains the Android build workflow. The full application source is not yet in this repository.

## Required source archive

Upload the original Google AI Studio project ZIP to the repository root with this exact name:

`source-archive.zip`

The workflow extracts the archive, installs dependencies, builds the React/Vite app, initializes Capacitor Android, compiles a debug APK, and publishes it as the `ParikshaPrep-Pro-debug-apk` Actions artifact.

## Build

After `source-archive.zip` is pushed to `main`, GitHub Actions starts automatically. Open the Actions tab, select the latest **Build ParikshaPrep Pro Android APK** run, and download the APK artifact after the run succeeds.

Requirements in the archive: root-level `package.json`, Vite build script, and the app source/assets. The original export ZIP has these files at its root.
