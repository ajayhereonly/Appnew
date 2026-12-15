# ParikshaPrep Pro Android build

This repository contains the GitHub Actions workflow for building the Android APK.

## Required source archive

Upload the cleaned **ParikshaPrep-Pro-Fixed-Source.zip** archive to the repository root and name it exactly:

`source-archive.zip`

The archive must contain root-level `package.json`, `capacitor.config.ts`, `index.html`, `src/`, and `public/`.

The workflow extracts the source, installs dependencies, builds the Vite app, initializes/synchronizes Capacitor Android, compiles a debug APK, and uploads it as the `ParikshaPrep-Pro-debug-apk` artifact.

## Build

After `source-archive.zip` is pushed to `main`, GitHub Actions starts automatically. Open **Actions → Build ParikshaPrep Pro Android APK**, then download the APK from the successful run's **Artifacts** section.

Do not commit `.env.local`, Gemini API keys, database passwords, OAuth client secrets, or Firebase service-account credentials.
