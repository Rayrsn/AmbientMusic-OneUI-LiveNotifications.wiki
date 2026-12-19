# Enabling On Demand

On firmware that does not point `config_defaultMusicRecognitionService` at the Google App (such as Samsung One UI), On Demand (online) music recognition **requires root or a Magisk overlay**.

## Why Shizuku shell (non-root) cannot run On Demand

An earlier attempt (`8839094`) tried binding directly to Google App's `SoundSearchService` from the Shizuku shell (`uid=2000`) and was reverted (`99e90e3`). On Android, `ActivityManager` rejects that bind with:

```
Permission Denial: Accessing service com.google.android.googlequicksearchbox/com.google.android.apps.search.soundsearch.service.SoundSearchService
  from pid=..., uid=2000 that is not exported from uid ...
```

`SoundSearchService` is gated by `android.permission.BIND_MUSIC_RECOGNITION_SERVICE`, which is only available to `system_server` (via `config_defaultMusicRecognitionService`) or root (`uid=0`).

## Requirements

- Android 12 or above
- ARMv8 (64-bit) CPU
- Either:
  - Firmware where `config_defaultMusicRecognitionService` already points to the Google App (for example Pixels), **or**
  - **Root** / a Magisk overlay setting `config_defaultMusicRecognitionService`
- A compatible **`.sa`** bundle build of the Google App (`com.google.android.googlequicksearchbox`) containing `sound_search_fingerprinter_split` (note: the old `.29` suffix in older docs is outdated)

## Upstream documentation

For general On Demand setup instructions, see the upstream wiki page:
[KieronQuinn/AmbientMusicMod — Enabling On Demand](https://github.com/KieronQuinn/AmbientMusicMod/wiki/Enabling-On-Demand)
