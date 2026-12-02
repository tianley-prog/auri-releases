# Auri for Mac

Auri catches the to-dos that pop into your head, sorts them out for you on your own Mac, and reminds you on time.

**[Download the latest Auri for Mac](https://github.com/tianley-prog/auri-releases/releases/latest/download/Auri.dmg)** · [All versions](https://github.com/tianley-prog/auri-releases/releases)

Requires a Mac with Apple silicon (M1 or later) and macOS 14 Sonoma or later.

## Install

1. Open `Auri.dmg` and drag **Auri** into **Applications**.
2. Open Auri from Applications.

Auri is not notarized by Apple yet, so the first time you open it macOS says it cannot verify the developer:

- **macOS 15 Sequoia or later:** click **Done**, open **System Settings › Privacy & Security**, scroll down and click **Open Anyway** next to “Auri was blocked”, then confirm.
- **macOS 14 Sonoma:** Control-click Auri in Applications, choose **Open**, then click **Open**.

You only do this once. Notarized versions will open with a double-click.

## Check the download (optional)

Each release lists the SHA-256 of `Auri.dmg`. In Terminal:

```
shasum -a 256 ~/Downloads/Auri.dmg
```

The result should match the one on the release page.

## Privacy

Auri's AI runs on your Mac. No account, no tracking. It goes online only for the weather and for model downloads you agree to.
