<div align="center">

# Konspekt

**Record and transcribe meetings on your Mac — with summaries and action items.**<br>
Audio and text stay on your computer; cloud services are optional.

[**Download for Mac**](https://github.com/Basir777/konspekt-releases/releases/latest) · [Русский](README.md)

macOS 15 or later · Apple Silicon Mac (M1 or newer)

</div>

---

## What it does

- **Records meetings and calls.** Your microphone and the Mac's audio are captured as two separate tracks, so your words and the other side's never get mixed. A floating control shows the timer and audio levels, with pause and bookmarks.
- **Transcribes offline.** Whisper or GigaAM run right on your Mac. The text is split into timestamped lines; click a line to play that moment.
- **Tells speakers apart.** Voices are separated automatically, and people you've named are recognized in later meetings. Fixing a mistake is easy: rename a speaker or move a line to someone else.
- **Shows text while you record.** A live transcript appears during the meeting and can be translated on the fly.
- **Writes the summary.** Key points, decisions, open questions, tasks with due dates and owners, a meeting timeline and a mind map. Every item links back to the moment in the recording.
- **Answers questions** about one recording, a topic spanning several meetings, or your whole library.
- **Sends tasks** to Apple Reminders (they show up on your iPhone) or to Aspro Cloud.
- **Exports** to Markdown, HTML, PDF, Word, TXT and SRT — by hand or automatically to a folder of your choice.
- **Picks up recordings from your iPhone** — from Voice Memos and from an iCloud Drive folder.
- **Translates your voice in a call.** You speak your language; the other side hears the translation.
- **Updates itself.** New versions are verified by a digital signature and installed after you quit; updates wait while you record.

The interface is in Russian. Speech recognition, summaries and translation support many languages.

## Privacy

- Recording, transcription, speaker separation and summaries with the built-in YandexGPT model work **on your Mac without internet**.
- No account and no server of our own; no usage data is collected. The app goes online only to download models and check for updates.
- Cloud services (OpenAI, Anthropic, DeepSeek, Groq, ElevenLabs) are optional: you use your own API key and confirm before anything is sent. Keys are stored in the macOS Keychain.

## Install

1. Download the `.dmg` file from the [latest release](https://github.com/Basir777/konspekt-releases/releases/latest) (under Assets).
2. Open it and drag Konspekt into Applications.
3. Launch Konspekt from Applications. The setup assistant helps you grant microphone and audio access and download models.

The app is not notarized by Apple, so macOS may stop it on first launch. If that happens, open System Settings → Privacy & Security and click "Open Anyway" next to the message about Konspekt. [Apple's guide](https://support.apple.com/en-us/102445).

**Models** are downloaded once, inside the app:

| Model | Used for | Size |
|---|---|---|
| GigaAM v3 | Russian speech recognition | ≈ 443 MB |
| Whisper Large v3 Turbo | Speech recognition in many languages | ≈ 1.6 GB |
| Voice model | Separating and recognizing speakers | separate download |
| YandexGPT 5 Lite | Offline summaries and answers | ≈ 4.9 GB |

Plain recording needs no models.

## Updates

Once a day the installed app checks this repository and offers the new version: Settings («Настройки») → General («Общие») → Updates («Обновления»). Recordings, summaries, settings and keys are kept. See what changed in [Releases](https://github.com/Basir777/konspekt-releases/releases).

## Feedback

Found a bug or missing a feature? Open an [issue](https://github.com/Basir777/konspekt-releases/issues). If Konspekt is useful to you, a ⭐ helps others find it.
