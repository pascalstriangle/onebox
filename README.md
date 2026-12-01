<img src="logo.svg" width="64" height="64" alt="">

# Onebox

One inbox for WhatsApp, Messenger, Instagram, LinkedIn, Signal and email, with **one thread per person** instead of one per network.

Onebox runs entirely on your own computer. There is no Onebox account and no Onebox server: your chats and logins stay on your machine.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/inbox-dark.png">
  <img src="screenshots/inbox.png" alt="Onebox showing one person's WhatsApp, Instagram and LinkedIn messages as a single thread, with a switch to choose which network a reply goes out on">
</picture>

<sub>Screenshots show made-up sample chats.</sub>

## Download

**[Get the latest version](https://github.com/pascalstriangle/onebox/releases/latest)**

| | File | Needs |
| --- | --- | --- |
| Mac | `Onebox-…-arm64.dmg` | Apple Silicon Mac (M1 or newer) |
| Windows | `Onebox-…-win-x64.zip` | 64-bit Windows. Not yet tested on a real Windows PC; expect first-run problems. |

This is an early version (0.1). Things will break.

### Install on a Mac

1. Open the downloaded image and drag Onebox onto the Applications folder.
2. Open Onebox. macOS will say it cannot check the app, because this version is not yet signed with an Apple Developer ID.
3. Close the warning, open **System Settings > Privacy & Security**, scroll down and click **Open Anyway** next to the Onebox message.

After that it opens normally.

### Install on Windows

Unzip the folder anywhere and start `Onebox.exe`. If Windows shows "Windows protected your PC", click **More info**, then **Run anyway**.

## What it does

- **One thread per person.** Chats with the same person on different networks are shown together. Replies go to the network they last wrote on, or the one you pick.
- **Priority, lists and archive** to keep the inbox short.
- **Branches** keep one topic with one or more people apart from the main threads.
- **To-dos** linked to the people they concern.
- **Voice message transcription** that runs on your computer; recordings are not sent anywhere.
- **AI (optional)**: summaries, reply suggestions and a time-limited autopilot, using your own Anthropic API key. Off until you add a key; messages go to Anthropic only when you use one of these features.

## More screenshots

| First start | Dark mode |
| --- | --- |
| ![The welcome screen with a button for each network that can be connected](screenshots/welcome.png) | ![The same thread in dark mode](screenshots/inbox-dark.png) |

## Networks

| Network | How it connects |
| --- | --- |
| WhatsApp, Signal | QR code, as a linked device (Signal: Mac only) |
| Messenger, Instagram, LinkedIn | Sign-in window inside the app |
| Email | IMAP + SMTP with an app password |

## Please read before connecting an account

Onebox talks to these networks through open-source bridges that use the networks' unofficial, reverse-engineered protocols. That is against the terms of service of most of these networks. Meta and LinkedIn in particular sometimes challenge or restrict accounts that sign in this way. **You use Onebox with your accounts at your own risk.**

## Privacy

- Everything listens on your own computer only. Messages and logins are stored in your user folder (`~/Library/Application Support/Onebox` on a Mac, `%APPDATA%\Onebox` on Windows).
- The app makes two kinds of outside connections of its own: to the chat networks you connect, and once a day to GitHub to see whether a newer version exists. That check sends nothing about you and installs nothing; it only shows a link.
- If you switch on the optional AI, the messages a feature needs are sent to Anthropic when you use it.
- On a Mac the app asks for Touch ID before it shows your messages.

## Licences

The Onebox app itself is free to download and use; its source code is not published.

Onebox includes programs made by other people: the [mautrix](https://docs.mau.fi/bridges/) bridges (AGPL-3.0), a Matrix server (Tuwunel on Mac, Apache-2.0; Dendrite on Windows, AGPL-3.0), Node.js and Electron. They are unmodified and run as separate programs next to Onebox. Their licences and the addresses of their source code are in the `Licenses` folder of each download.

Onebox is not affiliated with or endorsed by WhatsApp, Meta, Instagram, LinkedIn, Signal or any other network it connects to.
