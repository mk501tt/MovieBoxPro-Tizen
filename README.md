# MovieBoxPro for Tizen

**Unofficial community client for Samsung Smart TVs**

MovieBoxPro for Tizen is an independent hobby project that brings a remote-friendly MovieBoxPro client to Samsung televisions running Tizen OS. It started as a personal project to avoid the need for a separate streaming device.

The application combines a Lightning-based catalog interface with Samsung's native AVPlay engine. The goal is a responsive, television-first experience, including on older Samsung hardware.

> **Project status:** v1.0.23 release candidate. This repository is currently intended for private development and authorized testing. Public redistribution of the inherited client bundle, branding and service integration is pending rights and security review. The sanitized source does not include live service credentials; its live sign-in is unavailable unless an authorized configuration is supplied. Do not publish credential-bearing WGT files.

## Features

- Lightning-based home, movie and TV show browsing
- Search, collections, watchlists and continue watching
- TV remote navigation and focus management
- QR code and pairing-code sign-in (requires authorized service configuration)
- Samsung AVPlay playback with audio and subtitle controls
- Episode selection, playback settings and restart controls
- Artwork caching and a dark, television-oriented interface

## Compatibility

The development reference is the Samsung UE55MU7000 (2017, Tizen 3.0). Earlier builds have been tested on this model. The latest release candidate still requires full on-device acceptance testing. Other Samsung TV models and firmware versions are not yet verified. Installation success does not guarantee playback compatibility.

## Installation using Apps2Samsung

Use this method only with an authorized WGT package that you are permitted to install. No Tizen Studio or VS Code is required for the installation itself.

### 1. Prepare the installer

- Download [Apps2Samsung](https://github.com/Apps2Samsung/Apps2Samsung/releases).
- Connect the TV and the computer (or supported mobile device) to the same local network.
- Obtain the authorized `.wgt` package for the version you want to test. Do not extract it.

### 2. Enable Developer Mode on your Samsung TV

1. Open Smart Hub and navigate to **Apps**.
2. Enter `12345` using the remote or on-screen number keypad. On some models, you must open App Settings first.
3. Enable **Developer Mode**.
4. Enter the local IP address of the device running Apps2Samsung as the **Host PC IP**.
5. Restart the TV completely.

See the [Apps2Samsung wiki](https://github.com/Apps2Samsung/Apps2Samsung/wiki) for model-specific instructions, or use **Fix Developer Mode** in Apps2Samsung if offered.

### 3. Install the WGT package

1. Open Apps2Samsung and select your TV. If discovery fails, check the network and Developer Mode settings.
2. Follow the installer prompts to provision your own Samsung signing certificates, if needed. A Samsung account may be required.
3. Open the **Install** tab and choose **Install a file…** (the label may vary by version).
4. Select the authorized `.wgt` file and press **Install**.
5. Open MovieBoxPro from the TV's Apps menu after installation completes.

Apps2Samsung signs the package using your own signing profile. The developer's personal Samsung certificates are not required.

### 4. Sign in

Use the QR code or pairing code shown by the app with your own authorized account. If the screen says a code is unavailable, the service configuration may be missing or the provider may be unreachable. The clean source build intentionally has no live provider credentials.

## Updating and troubleshooting

Install newer authorized WGT packages through Apps2Samsung using the same signing profile and package ID. If an author-certificate mismatch prevents installation, use the original signing profile or uninstall the previous app and reinstall. Uninstalling may remove saved settings and the login session.

If the app cannot be installed or playback fails, check the TV model, firmware, network, certificate profile and media compatibility. For bug reports include the app version, TV model/year, reproduction steps and redacted error messages. Never include account tokens, QR payloads, login codes or device IDs.

## Development

The source uses JavaScript, HTML, CSS, Lightning and Tizen AVPlay. The sanitized development snapshot provides local checks and a staged Tizen build. With Node.js 20 or later:

```sh
npm test
npm run build:stage
```

See the build and compatibility guides in `docs/` when the source tree is available. Offline tests do not replace hardware testing.

## Credits and licensing

Created and maintained by **Mustafa**. Original project contributions are intended for open-source licensing once ownership and third-party compatibility have been established. A project-wide license is not yet asserted. Existing upstream copyright and license notices remain in effect; see `THIRD_PARTY.md`.

## Disclaimer

This is an unofficial, independent project and is not affiliated with or endorsed by Samsung or MovieBoxPro. It does not host or provide media content, subscriptions or account access. Users are responsible for complying with applicable service terms and using only content and services they are authorized to access.
