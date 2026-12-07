# Auri for Mac · Early Access

Auri catches the to-dos that pop into your head, sorts them out for you on your own Mac, and reminds you on time.

## Download

**[⬇ Download Auri for Mac](https://github.com/tianley-prog/auri-releases/releases/latest/download/Auri.dmg)**

| | |
|---|---|
| Version | 0.1.0 (early access) |
| Released | Dec 2, 2026 |
| File | `Auri.dmg`, 22 MB |
| Requires | A Mac with Apple silicon (M1 or later), macOS 14 Sonoma or later |
| SHA-256 | `d2a99b3ba6843837877930731be7660233260335f2a6ae82ffdefc502dffa747` |

[All versions and what changed](https://github.com/tianley-prog/auri-releases/releases)

## Install, step by step

Auri is currently going through Apple's notarization process. Until it is notarized, macOS asks you to confirm the first time you open it. This is the standard macOS message for any app that has not been notarized yet. You only do it once, and it takes about a minute.

**1. Download.** Click **Download Auri for Mac** above. `Auri.dmg` goes to your Downloads folder.

**2. Copy Auri to Applications.** Double-click `Auri.dmg`. In the window that opens, drag **Auri** onto the **Applications** folder beside it. Then eject the Auri disk (the ⏏ next to it in Finder's sidebar).

**3. Open Auri.** Open your **Applications** folder and double-click **Auri**.

**4. Confirm it the first time.**

On **macOS 15 Sequoia or later**:

1. A message says Apple could not verify “Auri” is free of malware, with two buttons. **Click Done, not Move to Trash.** (If this message appears when you open `Auri.dmg` instead, the same steps open it.)
2. Next: Please open **System Settings** (Apple menu › System Settings) and click **Privacy & Security** in the sidebar.
3. Scroll down to **Security**. Next to “Auri” was blocked to protect your Mac, click **Open Anyway**. (It shows for about an hour after the message.)
4. Click **Open Anyway** again in the message that appears, then enter your Mac's password or use Touch ID.
5. Double-click **Auri** again to start it.

On **macOS 14 Sonoma**:

1. In Applications, Control-click (or right-click) **Auri** and choose **Open**.
2. Click **Open** in the message that appears.

Auri opens, and from now on it opens like any other app. Apple's own guide to these steps: [Open a Mac app from an unknown developer](https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unidentified-developer-mh40616/mac).

**5. Voice input (optional).** The first time you press the microphone, macOS asks to let Auri use the microphone and speech recognition. Click **Allow** to talk to Auri; typing works without it.

## Is Auri safe to install?

Yes. Here is exactly what Auri does on your Mac:

- **Signed, and unchanged since it was built.** Auri is code-signed. You can check that your download is the exact file published here: in Terminal, run `shasum -a 256 ~/Downloads/Auri.dmg` and compare the result with the SHA-256 above.
- **Your notes stay on your Mac.** Auri's AI runs on your own computer: Apple's on-device model, or an open model you choose to download. Your notes and to-dos are never sent anywhere.
- **No account, no tracking, no ads.** Auri sends no data about you or how you use it.
- **Online for two things only.** The weather for the city you choose (Open-Meteo), and a model file when you agree to download one (Hugging Face).
- **Few permissions.** Only the microphone and speech recognition, and only when you use voice input. Auri never asks for screen recording, accessibility, your files, contacts or location.
- **Leaves nothing behind.** Settings › General › **Uninstall Auri…** removes Auri and everything it saved on your Mac.
