# Troubleshooting

## Log file

`%LocalAppData%\Reticle\Reticle.log`

The log records start-up, settings problems, Ease of Access changes and any unhandled errors. Attach it when you report a bug.

## Clicks don't reach some windows

Windows quietly ignores clicks that a normal program sends to **elevated** (administrator) windows, such as Task Manager, Registry Editor or installers. Reticle can only click there when all of these are true:

- you installed it with the installer, so it's under `C:\Program Files\Reticle`
- it's a Release build, signed with the Reticle certificate
- the installer trusted that certificate

If you copied `Reticle.exe` somewhere else, or you're running a Debug build, clicks on elevated windows don't arrive. Reinstall with the setup program. See [[Signing and uiAccess|Signing-and-uiAccess]].

## "A referral was returned from the server" or Reticle won't start

A Release `Reticle.exe` asks Windows for uiAccess, and Windows only starts it when it's signed by a trusted publisher **and** installed under Program Files. Start it from the Start menu shortcut, not from a copy in another folder.

## Nothing happens when I dwell

- Check that the toolbar isn't on **Rest**.
- Hold the pointer inside the target square. If it moves out before the ring fills, the dwell starts again.
- After a click, move out of the square and come back. Reticle won't click the same spot twice while you stay put.
- Head trackers and eye trackers can jitter. Increase the **Target size** in [[Settings]].

## Clicks happen too fast or too slowly

Change **Dwell time** in [[Settings]]. The ring starts filling after a short settle time (one tenth of the dwell time), so the click lands about 1.1 × the dwell time after you stop moving.

## Reticle doesn't start on the sign-in screen

- Check that **On the sign-in screen** is ticked in Settings. Changing it needs administrator approval.
- Reinstall if `C:\Program Files\Reticle\Reticle.Launcher.exe` is missing. Ease of Access starts the launcher, not `Reticle.exe`.
- Look for `Ease of Access LocalMachine start set to True` in the log.

## Reticle says it is already running

Each desktop runs one copy. Look for the icon in the notification area; it might be under the overflow arrow (`^`).

## Settings reset themselves

When `settings.xml` isn't valid XML, Reticle deletes it and starts with defaults. The log records this as `Settings file is not valid XML`.

## Still stuck?

[Open an issue](../issues/new) with your Windows version, the Reticle version (shown in the installer and in *Apps → Installed apps*), what you expected, what happened, and the log file.
