# 🧾 StreamReceipt

**Print live stream events on a real receipt printer.**
Subs, bits, raids, follows, channel points, hype trains and donations roll out of your printer live, as a receipt.

StreamReceipt is a Windows app that runs entirely on your own PC. No account with us, no cloud server.

[**⬇️ Download the latest version**](https://github.com/patrickvanschaik/streamreceipt-releases/releases/latest) · [Website](https://mraardappel.nl/streamreceipt) · [Twitch](https://twitch.tv/mraardappel)

> ℹ️ The app's interface is currently in **Dutch**. Menu names below are shown as they appear in the app.

---

## Features

- **Live Twitch events**: subs, resubs, Prime subs, gift subs and community gifts, bits, raids, follows, channel point redemptions, hype trains, charity donations, shoutouts, polls and predictions.
- **Tips via StreamElements**. For each event you choose whether it comes from Twitch or StreamElements, so you never get duplicate receipts.
- **One receipt per event**, and a community gift can print as a single summary receipt.
- **Bulk receipt**: an overview of everything that happened during your stream. It starts when you go live and only prints when you press the button.
- **Hype train receipt** with the level, duration and every contribution once the train ends.
- **Receipt designer**: design your own receipts with drag and drop, using text, avatars, lines and more.
- **Mock studio**: test everything without going live.
- **Discord** (optional): a copy of every printed receipt posted as an image in a channel.
- **Print queue** with automatic retries, and a pause button for when chat gets wild.
- **In-app updates**: one click and you're up to date.

## Requirements

| | |
|---|---|
| **PC** | Windows 10 or 11 (64-bit) |
| **Printer** | A thermal **ESC/POS receipt printer**, 58 or 80 mm, over USB or network. For example Epson TM series, Star TSP, Xprinter, Munbyn, Rongta, Bixolon or Citizen. |
| **Account** | A Twitch account (your streaming account). StreamElements and Discord are optional. |

> Not sure your printer works? Most affordable thermal receipt printers speak ESC/POS. If it says so on the box or in the manual, you're good.

## Installation

1. Download **`StreamReceipt-Setup-<version>.exe`** from the [latest release](https://github.com/patrickvanschaik/streamreceipt-releases/releases/latest), under *Assets*.
2. Double-click the file. No admin rights needed; you get a shortcut on your desktop and in the Start menu.
3. Seeing a blue **Windows SmartScreen** warning? Click **More info → Run anyway**. It appears because the installer isn't digitally signed (yet).

> You only need the `.exe` file. The `.blockmap` and `latest.yml` files are used by the app for updates.

## Getting started

1. **Printer**: install your printer's driver and switch it on. StreamReceipt detects most receipt printers automatically. If not, pick yours under *Instellingen → Printer* (Settings → Printer). Choose your paper width (80 or 58 mm) under *Instellingen → Bon* (Settings → Receipt) and print a **test page**.
2. **Twitch**: go to *Koppelingen* (Connections) and click **Inloggen met Twitch** (Log in with Twitch). Enter the code at twitch.tv/activate and you're done. Log in with the account you stream on.
3. **StreamElements** (optional, for tips): paste your JWT token under *Koppelingen*. The app shows step by step where to find it.
4. **Choose what to print** under *Instellingen → Events*, and design your receipts in the *Bon designer* (Receipt designer).
5. Test everything in the **Mock studio** and go live! 🎉

## Updates

StreamReceipt checks for new versions by itself: shortly after starting and then every few hours. You can also check via **Instellingen → Over StreamReceipt → Controleren op updates** (Settings → About StreamReceipt → Check for updates).

Download the update in the app and click **Herstarten en bijwerken** (Restart and update). Your settings, designs and connections are kept.

## Privacy and security

- Everything runs **locally on your PC**. The built-in server is only reachable from your own computer.
- Your Twitch login, StreamElements token and Discord webhook are stored **only on your own PC**, in `%APPDATA%\StreamReceipt`. They're also never included in a backup export.
- StreamReceipt only talks to Twitch, StreamElements, Discord (if you enable it) and GitHub (for updates).

## FAQ

**Nothing comes out of my printer.**
First print a test page via *Instellingen → Printer*. Check that the right printer is selected and that no job is stuck in the Windows print queue. Use the manufacturer's driver, not "Microsoft Print to PDF" or similar.

**The receipt is too narrow or gets cut off.**
Select the correct paper width under *Instellingen → Bon*. If your printer is different, choose *Anders* (Other) and enter the width in pixels.

**My printer has no cutter.**
Turn off *Automatisch afsnijden* (Auto cut) under *Instellingen → Bon*.

**Will I get duplicate receipts if I use both Twitch and StreamElements?**
No. You choose one source per event, and duplicate events are also detected automatically.

**I haven't used the app in a while and Twitch stopped working.**
Log in again under *Koppelingen*. Twitch logins expire if you haven't opened the app for about a month.

**How do I uninstall StreamReceipt?**
Via *Windows Settings → Apps*. Your settings stay in `%APPDATA%\StreamReceipt`; delete that folder if you want to remove everything.

## About this repository

This repository only hosts the **downloads and updates** for StreamReceipt. The source code is not public.

Questions, ideas or found a bug? Open an [issue](https://github.com/patrickvanschaik/streamreceipt-releases/issues) or ask in chat during a stream at [twitch.tv/mraardappel](https://twitch.tv/mraardappel).

---

Made with 🥔 by **MrAardappel**
