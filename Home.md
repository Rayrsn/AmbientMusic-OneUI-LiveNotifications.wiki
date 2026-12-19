# Ambient Music for One UI (Live Notifications)

This wiki documents derivative-specific changes and setup notes for [`Rayrsn/AmbientMusic-OneUI-LiveNotifications`](https://github.com/Rayrsn/AmbientMusic-OneUI-LiveNotifications).

## On Demand Recognition Fix (Samsung One UI / Rootless)

On Demand recognition **no longer requires root** on OEM firmware (such as Samsung One UI) where `config_defaultMusicRecognitionService` is not set to the Google App.

- See [[Enabling On Demand]] for what changed, requirements, and troubleshooting notes.
- Commit: [`8839094`](https://github.com/Rayrsn/AmbientMusic-OneUI-LiveNotifications/commit/8839094)

## Related Changes

- **Now Bar (One UI 9 / Android 17):** By default, the Live Update publisher attaches `android.ongoingActivityNoti.automation = true` on Samsung devices when `enable_notification_nowbar_test` is off so Ambient Music appears in the lockscreen Now Bar **without** enabling Live Notifications for every app. Enabling the global Developer Options flag (`enable_notification_nowbar_test=1`, or via Shizuku) remains available as an alternative path. Commit: [`fb17290`](https://github.com/Rayrsn/AmbientMusic-OneUI-LiveNotifications/commit/fb17290).
