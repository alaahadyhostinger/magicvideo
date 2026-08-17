# Magic Video

Video conversion and editing utilities. By [Advanced Management Solutions](https://amsol.ca).

**Current release: 1.1** — drag and drop files straight into the Editor. See the
[release notes](https://github.com/alaahadyhostinger/magicvideo/releases/latest).

## Download

| Platform | File | Link |
|---|---|---|
| Windows 10/11 (64-bit) | `magicvideo-setup.exe` | [Download](https://github.com/alaahadyhostinger/magicvideo/releases/latest/download/magicvideo-setup.exe) |
| macOS | `magicvideo-macos.dmg` | Coming soon |

These links always resolve to the newest release. A friendlier download page lives at
[download.amsol.ca](https://download.amsol.ca).

Every release stays available on the
[releases page](https://github.com/alaahadyhostinger/magicvideo/releases) if you need an
older build. Each one also carries a version-stamped copy of the installer, such as
`MagicVideo-1.1.0-Setup.exe`, for pinning a specific version.

## Installing on Windows

Run `magicvideo-setup.exe` and follow the installer. Windows SmartScreen may warn that the
publisher is unrecognised because the build is not code-signed; choose
**More info → Run anyway**.

Upgrading over an earlier version replaces it in place and keeps your settings. If the
previous version was installed for all users, Windows asks for administrator permission so
the upgrade can write to `Program Files`.

The installer, like the application, runs in English, French, Spanish, Italian, German and
Arabic.

## After installing

Some YouTube downloads fail with **HTTP Error 403** until a JavaScript engine is available,
because YouTube protects its media links with a JavaScript challenge. Install
[Deno](https://deno.com/) and restart the app:

```
winget install --id DenoLand.Deno --exact
```

**Settings → Dependencies** reports what was found. If 403 errors continue, enable the
solver-script option in that same panel.

`ffmpeg` is bundled with the installer; there is nothing to install for it.

## macOS

The macOS build is not available yet. When it ships it will be published here as
`magicvideo-macos.dmg`, and the download page will pick it up automatically.

## Note on signing

These builds are not code-signed, which is why the SmartScreen warning above appears. Signing
requires a paid Windows developer certificate.
