# Build the APK using only an Android phone

This project includes a GitHub Actions workflow at `.github/workflows/build-apk.yml`.

1. In your phone browser, sign in to GitHub and create a **public or private** repository (for example `IceFishingAnalyzer`).
2. Extract this ZIP on your phone. Upload the *contents inside* the `IceFishingAnalyzer` folder to the repository root. Make sure `.github/workflows/build-apk.yml` is included. If your file picker hides dot-folders, use GitHub's web editor to create the workflow file at that exact path and paste its contents from this project.
3. Open the repository's **Actions** tab. Select **Build Android APK**, then tap **Run workflow** (or push to `main`).
4. Wait for the run to finish with a green check mark.
5. Open the completed run, scroll to **Artifacts**, and download `IceFishingAnalyzer-debug-apk`.
6. Extract the artifact ZIP. Tap `app-debug.apk` to install. If Android asks, allow your browser/files app to install unknown apps for this APK, then install it.

The workflow builds the current v0.1 starter app. It records results manually and shows counts, percentages, history, and the most frequent past category. It does not yet capture the game screen or automatically recognize outcomes.
