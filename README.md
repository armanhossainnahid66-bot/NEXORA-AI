# NEXORA AI — Full Agent Starter v0.1

## What this starter actually does
- Bilingual-friendly command input (Bangla/English).
- Browser speech recognition when supported.
- Spoken responses using browser text-to-speech.
- Opens YouTube and Google; web search; tells time/date.
- Saves simple personal notes in this browser's localStorage.
- Shows activity logs and a 10-layer architecture status.

## What is NOT implemented yet
- No GPT/Gemini cloud model is connected.
- No always-on wake word or background microphone.
- No direct WhatsApp sending, arbitrary app control, call automation, or unrestricted device access.
- This is a browser/PWA prototype, not a native Android APK.

## Run on Android
1. Extract the ZIP using your file manager.
2. Open `index.html` in Chrome or a code editor's preview.
3. Allow microphone access if prompted.
4. Tap **Start Listening** and try:
   - `YouTube খোলো`
   - `Open Google`
   - `সময় কত?`
   - `Search Qatar jobs`
5. If voice recognition does not work from a local file, use the text command box. Microphone access may require HTTPS hosting.

## Install as an app
A PWA install generally requires the files to be hosted over HTTPS. Later, publish the folder using a free static hosting service such as GitHub Pages, then use Chrome's menu > Add to Home screen / Install.

## Security
- Do not put any private API key in `index.html`.
- Do not grant Accessibility, notification, contacts, or microphone access to unknown code.
- The saved memories stay in this browser on this device. Clearing browser data can remove them.
- The app only opens public websites from explicit commands. Sensitive actions should require confirmation.

## Planned architecture
1. Strategy & planning
2. Agent design and task decomposition
3. Model layer (local command router now; secure cloud model later)
4. Memory and knowledge (local notes now; structured DB/RAG later)
5. Tools and integrations
6. Orchestration and workflow logic
7. Guardrails and approvals
8. Logs, testing, and debugging
9. PWA deployment now; native Android build later
10. Monitoring and improvement
