### Android

There are a few options, in order of preference:

1. Download from the [Play Store][google_play].

2. Download from [F-Droid][f-droid].

   Note: If you use an Onyx Boox device, you should not use the F-Droid build as it cannot use the Onyx compatibility SDK.

3. Download and install `Saber_{version}.apk` from the latest [Release][releases].

### Linux

There are a few options, in order of preference:

**Option 1 (recommended):**

Install the flatpak from [Flathub][flathub]:

Find Saber in your Linux app store or use this command: `flatpak install flathub com.adilhanney.saber`.

**Option 2:**

Download `Saber-{version}-x86_64.AppImage` from the latest [Release][releases],
make it executable with `chmod +x Saber-*-x86_64.AppImage`, then run it.

The AppImage doesn't work on all systems especially Ubuntu-based distros, so I recommend the flatpak instead.

**Option 3:**

There's an unofficial [snap][snap] available thanks to @soumyaDghosh.
`sudo snap install saber`

However, the flatpak is preferred and usually more up-to-date than the snap.

### Windows

Download and install `SaberInstaller_{version}.exe` from the latest [Release][releases].

If you get missing dll errors, make sure you have [Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist) installed.

### iOS and macOS

Download Saber on the [App Store][app_store].


[app_store]: https://apps.apple.com/us/app/saber/id1671523739
[f-droid]: https://f-droid.org/packages/com.adilhanney.saber/
[flathub]: https://flathub.org/apps/details/com.adilhanney.saber
[google_play]: https://play.google.com/store/apps/details?id=com.adilhanney.saber
[releases]: https://github.com/saber-notes/saber/releases
[snap]: https://snapcraft.io/saber
