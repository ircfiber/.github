<div align="center">

[![IRC Fiber: your IRC, everywhere.](https://raw.githubusercontent.com/ircfiber/.github/main/assets/irc-fiber.jpg)](https://ircfiber.com/)

[**Create a free account**](https://ircfiber.com/register) · [Website](https://ircfiber.com/) · [Downloads](https://ircfiber.com/downloads) · [Screenshots](#user-content-screenshots) · [What's new](https://ircfiber.com/changelog) · [Support](https://ircfiber.com/support)

</div>

IRC Fiber stays in your channels after you close your laptop. It saves the messages you miss and keeps your networks and history in sync, so you can pick up the conversation on any device.

## Get IRC Fiber

One free account works in every app.

| Platform | Download | Requires |
| :-- | :-- | :-- |
| **Web** | [Open in your browser](https://ircfiber.com/login) | A modern browser on Windows, Mac, or Linux |
| **iPhone** | [Download on the App Store](https://apps.apple.com/us/app/irc-fiber/id6821302366) | iOS 16 or later |
| **Android** | [Download the APK](https://github.com/ircfiber/pages/releases/latest/download/ircfiber-android.apk) ([how to install](https://ircfiber.com/android)) | Android 8.0 or later |
| **Mac** | [Download for Mac](https://ircfiber.com/downloads/mac/latest) | macOS 15 or later, Apple silicon or Intel |
| **Windows** | [Download from the Microsoft Store](https://apps.microsoft.com/detail/9NS9CSS1GCSN) | Windows 10 (22H2) or Windows 11, x64 |

**Already have a favorite IRC client?** Keep using it. WeeChat, irssi, mIRC, HexChat, Halloy, Goguma, and others can connect to your account. Generate a password under **Settings → Bouncer**, then connect to `bnc.ircfiber.com` on port `7000` with TLS.

## Screenshots

**Web** · [Try the live demo](https://ircfiber.com/#demo)

![IRC Fiber in a browser, with the channel list, a conversation in #design, and members grouped by role](https://raw.githubusercontent.com/ircfiber/.github/main/assets/web-chat.png)

**iPhone** · Channel chat, IRC art, and message search

<p align="center">
  <img width="32%" src="https://raw.githubusercontent.com/ircfiber/pages/5edc7e5f98827f9705e44ba79b722b664f898e04/assets/gen/shots/chat.webp" alt="Catching up on messages in #fiber-nook on iPhone">
  <img width="32%" src="https://raw.githubusercontent.com/ircfiber/pages/5edc7e5f98827f9705e44ba79b722b664f898e04/assets/gen/shots/ansi.webp" alt="The IRC Fiber logo drawn with colored blocks in #ansi">
  <img width="32%" src="https://raw.githubusercontent.com/ircfiber/pages/5edc7e5f98827f9705e44ba79b722b664f898e04/assets/gen/shots/search.webp" alt="Two messages matching the search for bouncer">
</p>

## Explore the code

- **[android](https://github.com/ircfiber/android)**: the native Android app, written in Kotlin.
- **[engine](https://github.com/ircfiber/engine)**: holds IRC connections open, reconnects after a drop, and recovers missed messages.
- **[common](https://github.com/ircfiber/common)**: the D library for messages, network state, and storage that our services share.

## Community

- **Follow development:** [roadmap](https://github.com/ircfiber/.github/discussions/4) · [engineering notes](https://github.com/ircfiber/.github/discussions/categories/announcements) · [what shipped](https://ircfiber.com/changelog).
- **Join the conversation:** [share an idea](https://github.com/ircfiber/.github/discussions/categories/ideas), [ask a question](https://github.com/ircfiber/.github/discussions/categories/q-a) or [vote in a poll](https://github.com/ircfiber/.github/discussions/categories/polls).
- **Pick a first contribution:** [Android](https://github.com/ircfiber/android/labels/good%20first%20issue) · [Engine](https://github.com/ircfiber/engine/labels/good%20first%20issue) · [Common](https://github.com/ircfiber/common/labels/good%20first%20issue).
- **Get help:** visit [support](https://ircfiber.com/support) or join `#support` on `irc.ircfiber.com` (port `6697`, TLS).
- **Contribute:** read the [contribution guide](https://github.com/ircfiber/.github/blob/main/CONTRIBUTING.md) and [code of conduct](https://github.com/ircfiber/.github/blob/main/CODE_OF_CONDUCT.md).
- **Report a vulnerability:** follow the [security policy](https://github.com/ircfiber/.github/blob/main/SECURITY.md) to reach us privately.
