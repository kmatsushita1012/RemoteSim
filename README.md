[日本語版 README_ja.md](README_ja.md)

# RemoteSim

RemoteSim connects the macOS app on your Mac with the iOS app on your iPhone or iPad. The iOS app lets you view and control iOS simulators running on your Mac.

**Bring simulator feedback closer.** RemoteSim puts a live simulator view and its essential controls in your hands, so you can check UI changes without staying at your Mac.

To use RemoteSim, install the macOS app from Homebrew or a DMG, and install the iOS app from the App Store.

## Install the apps

### macOS app

#### Homebrew

```bash
brew tap kmatsushita1012/tap
brew install --cask remote-sim
```

To update an existing installation:

```bash
brew update
brew upgrade --cask remote-sim
```

#### DMG

Download the latest [RemoteSim.dmg](https://github.com/kmatsushita1012/RemoteSim/releases/latest/download/RemoteSim.dmg), open it, and move `RemoteSim.app` to Applications.

### iOS app for iPhone and iPad

Install RemoteSim from the App Store:

https://apps.apple.com/co/app/remotesim/id6777329399

## Quick start

1. Open the macOS app and RemoteSim on your iPhone or iPad.
2. Connect your Mac and iPhone or iPad to the same network or VPN.
3. Use automatic iCloud connection on first setup, or choose **Share App URL** in the macOS app settings and send the URL to your iPhone or iPad with AirDrop.
4. Select a simulator and start viewing or controlling it.

## What you can do

- View simulator screens in real time.
- Tap, swipe, and enter text remotely from your iPhone or iPad.
- Switch between available simulators.
- Use a full-screen view for focused UI checks.
- Reconnect using shared or automatically discovered connection information.

## Connection

Your Mac and iPhone or iPad must be reachable from one another on the same local network or VPN. The Mac app must be running and able to access the simulator you want to use.

## Releases

Download the latest build from the [Releases](https://github.com/kmatsushita1012/RemoteSim/releases) page. The public assets are signed, notarized, and available as a DMG or Homebrew Cask.

## Support

For questions or issue reports, use the [support form](https://forms.gle/zyBMXx3Ganz7zjMC8).
