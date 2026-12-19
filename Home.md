# Ambient Music for One UI (Live Notifications)

This wiki documents derivative-specific changes and setup notes for [`Rayrsn/AmbientMusic-OneUI-LiveNotifications`](https://github.com/Rayrsn/AmbientMusic-OneUI-LiveNotifications).

## On Demand Recognition (Samsung One UI)

On Demand (online) recognition **still requires root or a Magisk overlay** on OEM firmware such as Samsung One UI where `config_defaultMusicRecognitionService` is not set to the Google App. See [[Enabling On Demand]] for details.

## Key Fixes

- **Now Bar (One UI 9 / Android 17):** By default, the Live Update publisher attaches `android.ongoingActivityNoti.automation = true` on Samsung devices when `enable_notification_nowbar_test` is off so Ambient Music appears in the lockscreen Now Bar **without** enabling Live Notifications for every app. Enabling the global Developer Options flag (`enable_notification_nowbar_test=1`, or via Shizuku) remains available as an alternative path. Commit: [`fb17290`](https://github.com/Rayrsn/AmbientMusic-OneUI-LiveNotifications/commit/fb17290).
- **Android 14+ recognition crash:** Fixed `NoSuchMethodError` in `Extensions+IActivityManager.kt` by calling `bindServiceInstance`'s `long` flags overload via reflection with fallback to legacy `int` overloads. Commit: [`702590d`](https://github.com/Rayrsn/AmbientMusic-OneUI-LiveNotifications/commit/702590d).
- **PCM audio static / clipping:** Fixed `ShortArray.toByteArray()` to use `ByteOrder.LITTLE_ENDIAN` and clamped negative peaks in `applyGain()`. Commit: [`060ac3a`](https://github.com/Rayrsn/AmbientMusic-OneUI-LiveNotifications/commit/060ac3a). *(Keep **Alternative Encoding** turned OFF.)*
