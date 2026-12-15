# ParikshaPrep Pro — Android build

This repository is the Android build target for the ParikshaPrep Pro project.

## Current state

- Android APK GitHub Actions workflow: `.github/workflows/android-apk.yml`
- The original Google AI Studio application source and bundled question-bank data still need to be committed to this repository before a meaningful app build can run.
- The workflow builds a debug APK and publishes it as a downloadable Actions artifact after the complete app source is present.

## Expected source layout

The app source should include at least:
- `package.json` and lockfile
- `index.html`, `vite.config.ts`, `tsconfig.json`
- `src/` application code and assets
- `public/data/` bundled question banks

## Build

After the source is added, open **Actions → Build ParikshaPrep Pro Android APK → Run workflow**. Download the APK from the successful run's **Artifacts** section.

Do not commit API keys, OAuth client secrets, Firebase service-account credentials, or database passwords. Configure any future online services through GitHub/Vercel secrets.
