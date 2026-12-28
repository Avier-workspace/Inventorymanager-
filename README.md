# VyaparStock (Rust + Tauri 2 Android APK)

This folder is ready to upload directly to GitHub to compile an offline Android `.apk` using **GitHub Actions** — no local Rust or Android Studio install required.

## Steps to Get Your Downloadable APK

1. **Create a new GitHub repository** (e.g. `vyaparstock-android`).
2. **Upload all files from this zip** to the root of the repository (make sure the hidden `.github/workflows/android-apk.yml` file is included — easiest via `git push` or GitHub Desktop, or by creating `.github/workflows/android-apk.yml` directly in GitHub's web UI).
3. Open your repository's **Actions** tab, click **Build Android APK (Rust + Tauri 2)**, and wait for the build to finish (~8–12 minutes).
4. Scroll down to **Artifacts** and download **VyaparStock-Android-APK**.
5. Transfer the `.apk` to your Android phone and install it (enable *Install unknown apps* if prompted).

## Project Structure

- `dist/index.html` — Your self-contained offline VyaparStock app (no demo data, `.xls`/`.csv` import, multi-location Stock In/Out, GST billing).
- `src-tauri/` — Rust + Tauri 2 configuration, icon, and entry point (`lib.rs`, `main.rs`, `Cargo.toml`, `tauri.conf.json`).
- `.github/workflows/android-apk.yml` — Automated cloud build script for the ARM64 Android APK.
