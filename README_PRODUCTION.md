# Home - Production Project

## 🚀 Build Without Android Studio (Cloud Build)
1. Create a **Private** Repository on GitHub.
2. Upload all files from this ZIP (including the .github folder).
3. Go to the **Actions** tab on your GitHub repository.
4. The "Android Build" workflow will start automatically.
5. Once finished, click on the build run to download your **app-debug.apk**.

## 🔐 For Play Store (Signed AAB)
To generate a signed AAB for Play Store, you will eventually need to:
- Create a Keystore (.jks file).
- Add the keystore as a Secret in GitHub Settings.
- Update the workflow to use the signing action.

### Project Specs:
- Package: com.home.app
- Version: 1.0.0