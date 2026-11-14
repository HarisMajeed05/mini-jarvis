# Jarvis

I built Jarvis as my personal voice companion and social-skills coach. It is a native Android app that runs entirely on my phone, so I don't need a laptop or a server to use it.

## What it does

- Live voice chat through Groq, with a continuous flow so I never press a button per turn
- A wake word ("hey jarvis") that listens in the background, recognized offline with Vosk
- Memory of my previous chats, plus a daily check-in
- Voice commands for reminders, calls, WhatsApp messages and opening apps
- Practice mode and progress tracking for social skills
- A model picker: I enter my Groq key and choose from the models available to that key (default is `openai/gpt-oss-120b`)

## Stack

- Kotlin with plain Android Views (minSdk 26, targetSdk 34)
- Groq API: Whisper for speech to text, chat models for replies
- Vosk for the offline wake word
- GitHub Actions to build the APK

## Getting it on my phone

1. Push this repo to GitHub.
2. Open the Actions tab and run the `build-apk` workflow.
3. Download the APK from the finished run and install it.
4. Open the app, add my Groq key in Settings, then pick a model from the list.
5. Allow the microphone, notifications and "display over other apps" so the wake word can open the app.

## Security

- The Groq key is encrypted with Android Keystore (AES-GCM) and never leaves the phone except in calls to Groq.
- The model only picks a tool and its arguments. The phone builds the intent, resolves contacts, checks an app allowlist and asks me to confirm before any call, WhatsApp message or SMS.
- The accessibility service is limited to WhatsApp.
- Backups use PBKDF2 with AES-256-GCM and never include the Groq key.

## Project layout

```
android/app/src/main/java/com/jarvis/personal/
  Brain.kt      Groq calls, prompt, tools, memory
  MainActivity.kt, Screens.kt, Ui.kt    app and UI
  WakeService.kt                        wake word service
  Actions.kt, Reminders.kt, Backup.kt   phone actions, alarms, backup
.github/workflows/build.yml             cloud APK build
```

## Notes

I still test on a real device, so the wake word accuracy and UI alignment are the things I check first after each build. If "hey jarvis" is not picked up well, "computer" works as a fallback phrase.
