# VoiceInk

Private, on-device dictation for macOS. Press a hotkey, speak, your words appear at the cursor.

## Download

[**Download VoiceInk for macOS**](https://github.com/vinkumdev/voiceink/releases/latest)

Requires macOS 14 (Sonoma) or later. Apple Silicon and Intel both supported.

## Install

1. Download the `VoiceInk-x.x.zip` from the release page
2. Unzip → drag `VoiceInk.app` to `/Applications`
3. Open it from Launchpad. macOS will recognize it as a notarized Developer ID app — no security warnings.
4. Walk through the short onboarding (microphone + accessibility permissions, and pick a Whisper model)

## Features

- **On-device transcription**. Audio never leaves your Mac.
- Two engines:
  - **Whisper** (multiple sizes, multilingual)
  - **Parakeet** (fast, English-only)
- Optional AI polish via your own Anthropic or OpenAI API key
- Searchable local history of every transcript
- Customisable hotkey
- Lives in the menu bar — no Dock clutter

## Privacy

VoiceInk does not track you, does not phone home, and does not transmit your audio to any service. Transcription runs locally on your Mac.

If you choose to enable AI cleanup, only the resulting *text* (not audio) is sent to the API provider you select, using *your own* API key. We do not see or store your transcripts or keys.

## Support

Open an issue here, or email `vinkum099@gmail.com`.

## License

Proprietary — see [LICENSE](LICENSE). Source code is not distributed.
