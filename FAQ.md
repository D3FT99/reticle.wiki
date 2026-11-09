# FAQ

**Is Reticle free?**
Yes. It's MIT licensed.

**Does it work with eye trackers and head mice?**
Yes. Reticle works with any device that moves the Windows pointer. If your device jitters, increase the target size.

**Does Reticle move my pointer or snap it to buttons?**
No. Clicks land exactly where the pointer is.

**Why does the installer trust a certificate?**
Without uiAccess, Windows drops clicks aimed at administrator windows, and uiAccess requires a signed program from a trusted publisher. Reticle uses its own self-signed certificate, so the installer trusts it on your machine and the uninstaller removes that trust. See [[Signing and uiAccess|Signing-and-uiAccess]].

**Will Windows SmartScreen warn me?**
Probably, the first few times. The certificate is self-signed, so SmartScreen doesn't recognise the publisher. Choose *More info → Run anyway* if you trust the release you downloaded, and compare it against `SHA256SUMS.txt`.

**Can I use it without installing?**
You can build and run a Debug build from anywhere (see [[Building from Source|Building-from-Source]]). It can't click inside elevated windows, though.

**Which languages are supported?**
English and Portuguese (Portugal). See [[Contributing]] if you want to add another language.

**Does it support ARM64?**
Not yet. Releases are x64 only.
