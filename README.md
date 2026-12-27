# VideoGen AI Studio – Android MVP

This starter is an early, runnable foundation for an Android video creation app.

## Current features
- Kotlin + Jetpack Compose Android app
- Backend URL configuration
- Import PDF, PPTX, TXT and Markdown documents
- Extract document text through FastAPI
- Select an image as a background for generated slides
- Generate a scene storyboard from text
- Edit/remove/add storyboard scenes
- Render a basic MP4 using FFmpeg
- Preview the resulting MP4 inside the app using AndroidX Media3
- Generate an SRT subtitle file on the backend

## Not implemented yet
This is not yet a full generative-video product. It does not currently generate AI motion footage, AI narration, avatars, or a multi-track timeline editor. These require separate modules and, for generative video, typically a compatible cloud model or GPU server.

## Backend setup
Requirements: Python 3.11+, FFmpeg installed and available on PATH.

```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

Health check: `http://127.0.0.1:8000/health`
API docs: `http://127.0.0.1:8000/docs`

## Android setup
Open the `android` folder in Android Studio and sync Gradle. The default backend URL `http://10.0.2.2:8000` is for the Android emulator. For a physical device, use the computer's LAN IP address and ensure both devices are on the same Wi-Fi network.

The manifest allows cleartext HTTP for local development only. Use HTTPS for deployment. Do not expose the development server directly to the public internet.

## API endpoints
- `GET /health`
- `POST /extract` – multipart field `file`
- `POST /storyboard` – form fields `prompt`, `title`
- `POST /generate` – form fields `prompt`, `title`, `duration`, optional `image`

## Next milestones
1. AI script provider interface and scene regeneration.
2. TTS narration and subtitle timing.
3. Per-scene generated images and clips.
4. Native editing timeline with Media3.
5. Job queue, progress reporting, project persistence and secure cloud deployment.

Review licences for all dependencies and models before distributing the app commercially.

## Build an Android APK using an Android tablet (cloud build)

This repository includes `.github/workflows/android-apk.yml` so the Android project can be compiled in GitHub Actions without installing Android Studio on the tablet.

1. Create a repository on GitHub and upload the contents of this project ZIP.
2. Open the repository's **Actions** tab.
3. Select **Build VideoGen AI Studio APK**.
4. Tap **Run workflow** and wait for the build to finish.
5. Open the completed workflow run, find **Artifacts**, and download `videogen-ai-studio-debug-apk`.
6. Extract the artifact ZIP to obtain `app-debug.apk`, then install it on your Android device. Android may ask you to allow installation from that browser or file manager.

The APK is a debug build for testing, not a signed Play Store release.

## Important backend note

The app's video creation and document extraction features require the Python backend to be running and reachable from the tablet. The default `http://10.0.2.2:8000` address is for the Android emulator only. For a physical tablet, change **Backend server URL** in the app to the reachable address of your backend server. Do not expose the development server publicly; use a secured HTTPS deployment for remote access.
