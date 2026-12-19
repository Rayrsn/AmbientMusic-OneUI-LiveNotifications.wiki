# Enabling On Demand (Samsung One UI / Rootless)

Previously, On Demand (online) music recognition required root or a Magisk overlay on OEM firmware such as Samsung One UI, because `config_defaultMusicRecognitionService` does not point to the Google App on those devices.

## What changed

In commit [`8839094`](https://github.com/Rayrsn/AmbientMusic-OneUI-LiveNotifications/commit/8839094):

- **Direct connection via Shizuku shell:** When `config_defaultMusicRecognitionService` is not set to the Google App, Ambient Music Mod now connects directly to the Google App's recognition service on Android 12+ using the Shizuku shell's `MANAGE_MUSIC_RECOGNITION` and `CAPTURE_AUDIO_HOTWORD` privileges — **no root or Magisk overlay required**.
- **Best-effort microphone attribution for shell:** Because the shell UID does not hold `MANAGE_APP_OPS_MODES`, `RECORD_AUDIO` proxy AppOps attribution in `RootMusicRecognitionManager` is now best-effort when running as Shizuku shell (while keeping strict enforcement when running as root), preventing capture from being aborted.

## Requirements

- Android 12 or above
- ARMv8 (64-bit) CPU
- **Shizuku** running (not required on devices whose firmware already sets the system recognition service to the Google App, such as Pixels)
- A compatible `.sa` bundle build of the Google App installed (with `sound_search_fingerprinter_split`)

## Upstream documentation

For general On Demand setup background, see the upstream wiki page:
[KieronQuinn/AmbientMusicMod — Enabling On Demand](https://github.com/KieronQuinn/AmbientMusicMod/wiki/Enabling-On-Demand)
