<p align="center">
  <img src="assets/vogi-symbol.png" width="96" alt="Vogi logo">
</p>

<h1 align="center">Vogi</h1>

<p align="center">
  Chats, spaces and calls with the people you work and hang out with.<br>
  One app for your Mac, PC, Linux desktop and Android phone, or right in your browser.
</p>

<p align="center">
  <a href="https://github.com/VachaganGrigoryan/Vogi/releases/latest/download/Vogi-macOS-arm64.zip"><img src="https://img.shields.io/badge/macOS-Download-000000?style=for-the-badge&logo=apple&logoColor=white" alt="Download for macOS"></a>
  <a href="https://github.com/VachaganGrigoryan/Vogi/releases/latest/download/Vogi-Windows-x64.zip"><img src="https://img.shields.io/badge/Windows-Download-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Download for Windows"></a>
  <a href="https://github.com/VachaganGrigoryan/Vogi/releases/latest/download/Vogi-Linux-x86_64.AppImage"><img src="https://img.shields.io/badge/Linux-Download-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Download for Linux"></a>
  <a href="https://github.com/VachaganGrigoryan/Vogi/releases/latest/download/Vogi-Android.apk"><img src="https://img.shields.io/badge/Android-Download-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Download for Android"></a>
</p>

<p align="center">
  <a href="https://app.vogi.am"><b>Open Vogi in your browser</b></a> · <a href="https://vogi.am">vogi.am</a> · <a href="https://github.com/VachaganGrigoryan/Vogi/releases/latest">All downloads and release notes</a>
</p>

<p align="center">
  <img src="assets/screenshots/desktop-chat.png" width="860" alt="Vogi on the desktop: the home list and a direct chat">
</p>

## What you can do

- **Chat** one to one or in groups. Reply in threads, react, and send voice messages, photos and files.
- **Call** anyone in a chat with one tap, voice or video.
- **Join spaces** for your team or community, with channels that have a feed for posts and a chat for talk.
- **Stay on top of things:** pin and archive chats, filter by unread, and jump anywhere with search (<kbd>⌘K</kbd> / <kbd>Ctrl K</kbd>).
- **Light or dark**, following your system.

<p align="center">
  <img src="assets/screenshots/phone-home-dark.png" width="250" alt="Home on Android, dark theme">
  &nbsp;
  <img src="assets/screenshots/phone-chat.png" width="250" alt="A chat on Android">
  &nbsp;
  <img src="assets/screenshots/phone-call.png" width="250" alt="An incoming call on Android">
</p>

<p align="center">
  <img src="assets/screenshots/desktop-spaces.png" width="860" alt="A space's announcements channel on the desktop">
</p>

## Install

### In your browser

No install needed: open [app.vogi.am](https://app.vogi.am) in a recent Chrome, Edge, Firefox or Safari (iOS/macOS 16.4+). It works on phones too, with notifications and voice and video calls.

### macOS (Apple Silicon)

With Homebrew:

```sh
brew install --cask vachagangrigoryan/tap/vogi
```

Or download [Vogi-macOS-arm64.zip](https://github.com/VachaganGrigoryan/Vogi/releases/latest/download/Vogi-macOS-arm64.zip), unzip it and drag **Vogi** to Applications.

Vogi isn't notarized by Apple yet, so macOS blocks the first launch. Open **System Settings → Privacy & Security** and click **Open Anyway**. You only do this once.

### Windows 10 and 11 (x64)

Download [Vogi-Windows-x64.zip](https://github.com/VachaganGrigoryan/Vogi/releases/latest/download/Vogi-Windows-x64.zip), unzip it and run **Vogi.exe**. If SmartScreen warns you, choose **More info → Run anyway**. On Windows "N" editions, install the free Media Feature Pack first.

> The Windows app is new and hasn't been tested much yet. Please [report problems](https://github.com/VachaganGrigoryan/Vogi/issues).

### Linux (x86-64)

Pick one:

| Package | How to install |
|---|---|
| [AppImage](https://github.com/VachaganGrigoryan/Vogi/releases/latest/download/Vogi-Linux-x86_64.AppImage) (any distro) | `chmod +x Vogi-Linux-x86_64.AppImage && ./Vogi-Linux-x86_64.AppImage` |
| [.deb](https://github.com/VachaganGrigoryan/Vogi/releases/latest/download/Vogi-Linux-amd64.deb) (Ubuntu, Debian, Mint) | `sudo apt install ./Vogi-Linux-amd64.deb` |
| [.tar.gz](https://github.com/VachaganGrigoryan/Vogi/releases/latest/download/Vogi-Linux-x86_64.tar.gz) (manual) | unpack and run `./vogi` |

Vogi uses your system's WebKitGTK 4.1 (Ubuntu 22.04+, Debian 12+, Fedora 39+). If the AppImage or tarball doesn't start, install it: `sudo apt install libwebkit2gtk-4.1-0` or `sudo dnf install webkit2gtk4.1`. Vogi keeps you signed in through your desktop's keyring (GNOME Keyring or KWallet).

### Android 8+

Download [Vogi-Android.apk](https://github.com/VachaganGrigoryan/Vogi/releases/latest/download/Vogi-Android.apk) on your phone and open it. Allow your browser or file manager to install apps when Android asks.

### iPhone and iPad (test build, iOS 16.4+)

Vogi isn't on the App Store yet. You can install a test build yourself with your own free Apple ID:

1. On a Mac or Windows PC, install [Sideloadly](https://sideloadly.io) (or [AltStore](https://altstore.io)) and download [Vogi-iOS-unsigned.ipa](https://github.com/VachaganGrigoryan/Vogi/releases/latest/download/Vogi-iOS-unsigned.ipa).
2. Connect your iPhone with a cable, drop the `.ipa` into Sideloadly, enter your Apple ID and press Start.
3. On the iPhone, open Settings › General › VPN & Device Management, trust your Apple ID's developer profile, and turn on Settings › Privacy & Security › Developer Mode (the phone restarts).

With a free Apple ID the app stops opening after 7 days: sideload it again (AltStore can refresh it over Wi-Fi). The test build has no push notifications, so messages and calls arrive only while Vogi is open, and you sign in with the email code.

## Good to know

- Your account works on every device. Sign in with your email, and add a passkey later if you like.
- Updates: download the new version from [Releases](https://github.com/VachaganGrigoryan/Vogi/releases) and install it over the old one. On macOS, `brew upgrade --cask vogi` does it for you.
- Every download has a checksum in `SHA256SUMS.txt` on its release page. Android releases are always signed with the same key:
  `SHA-256 f9:75:c8:9d:00:c2:1c:1f:d6:a8:62:01:31:1a:9b:21:01:e7:a9:75:19:81:cd:fd:b0:73:3d:da:20:cc:fa:87:fe`
- Found a bug or have an idea? [Open an issue](https://github.com/VachaganGrigoryan/Vogi/issues).
