[日本語版 README_ja.md](README_ja.md)

# RemoteSim

**Bring simulator feedback closer.** RemoteSim puts a live simulator view and its essential controls in your hands, so you can check UI changes without staying at your desk.

## Quick start

1. Install the PC app with Homebrew or download the DMG.
2. Open the PC app and RemoteSim on your smartphone.
3. Connect both devices to the same network or VPN.
4. Use automatic iCloud connection on first setup, or choose **Share App URL** in the PC app settings and send the URL to your smartphone with AirDrop.
5. Select a simulator and start viewing or controlling it.

## Install the PC app

### Homebrew

```bash
brew tap kmatsushita1012/tap
brew install --cask remote-sim
```

To update an existing installation:

```bash
brew update
brew upgrade --cask remote-sim
```

### DMG

Download the latest [RemoteSim.dmg](https://github.com/kmatsushita1012/RemoteSim/releases/latest/download/RemoteSim.dmg), open it, and move `RemoteSim.app` to Applications.

## What you can do

- View simulator screens in real time.
- Tap, swipe, and enter text remotely.
- Switch between available simulators.
- Use a full-screen view for focused UI checks.
- Reconnect using shared or automatically discovered connection information.

## Connection

The PC and smartphone must be reachable from one another on the same local network or VPN. The PC app must be running and able to access the simulator you want to use.

## Releases

Download the latest build from the [Releases](https://github.com/kmatsushita1012/RemoteSim/releases) page. The public assets are signed, notarized, and available as a DMG or Homebrew Cask.

## Support

For questions or issue reports, use the [support form](https://forms.gle/zyBMXx3Ganz7zjMC8).
