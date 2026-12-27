# How to install Anki

Anki is free on computers. Download it from the official site: **<https://apps.ankiweb.net>**

The tutorial was recorded with **Anki 26.11**, which is the current version on the download page. Newer versions should work the same way for everything in the tutorial.

## Windows

**Requirements:** 64-bit Windows 10 (version 1703 or newer) or Windows 11 on an Intel or AMD processor, or Windows 11 on an ARM processor.

1. Go to <https://apps.ankiweb.net> and, under **Windows**, choose **Windows 10+ (x64)** or **Windows 11 (ARM)**.
   Not sure which one you need? Open **Settings > System > About** and look at **System type**. "x64-based processor" means x64, and "ARM-based processor" means ARM.
2. Save the installer (`.msi` file) to your Downloads folder.
3. Double-click the installer and follow the steps.
4. When it's done, double-click the new Anki star icon on your desktop to start Anki.

## macOS

**Requirements:** macOS 13 or newer, on Apple Silicon or Intel.

1. Go to <https://apps.ankiweb.net> and, under **macOS**, choose **macOS 13+ (Apple Silicon)** or **macOS 13+ (Intel)**.
   Not sure which one you have? Open the **Apple menu > About This Mac**. If it lists a chip such as M1, M2, or newer, choose Apple Silicon. If it lists an Intel processor, choose Intel.
2. Open the downloaded `.dmg` file.
3. Drag **Anki** into your **Applications** folder.
4. Open **Applications** and double-click **Anki**.

If you use Homebrew, you can install Anki with `brew install --cask anki` instead.

## Linux

**Requirements:** a recent 64-bit Linux. The download page lists Linux 2022 or newer for Intel/AMD (x64) and Linux 2024 or newer for ARM. The packaged version needs glibc 2.35 or newer on x64, or glibc 2.39 or newer on ARM. Distros built on musl instead of glibc aren't supported by the packaged version.

1. On Debian, Ubuntu, and similar distros (including Chromebooks with Linux turned on), install the libraries Anki needs first:

   ```bash
   sudo apt install libxcb-xinerama0 libxcb-cursor0 libnss3 libxcb-icccm4 libxcb-keysyms1
   ```

   On Arch, Manjaro, and similar distros:

   ```bash
   sudo pacman -S libxinerama xcb-util-cursor nss
   ```

2. Go to <https://apps.ankiweb.net> and download the Linux file for your processor: **Linux 2022+ (x64)** or **Linux 2024+ (ARM)**. Save it to your Downloads folder.
3. If your system doesn't have `zstd`, install it (`sudo apt install zstd` on Debian/Ubuntu, or `sudo pacman -S zstd` on Arch).
4. Open a terminal and unpack and install Anki. Replace the file and folder names with the ones you downloaded. For 26.11 on x64, the extracted folder is named `anki-26.11-linux-x86_64.tar`, including the `.tar` at the end:

   ```bash
   tar xaf Downloads/anki-26.11-linux-x86_64.tar.zst
   cd anki-26.11-linux-x86_64.tar
   sudo ./install.sh
   ```

   If `tar` complains about zstd, try `tar xaf --use-compress-program=unzstd` instead.
5. Start Anki by typing `anki` in the terminal, or open it from your applications menu.

**Easier option:** Anki is also on [Flathub](https://flathub.org/en/apps/net.ankiweb.Anki) for x64 and ARM. If you already use Flatpak, you can install it from there.

## Phones and tablets

- **Android:** [AnkiDroid](https://play.google.com/store/apps/details?id=com.ichi2.anki) is free. It's made by contributors.
- **iPhone and iPad:** [AnkiMobile](https://itunes.apple.com/us/app/ankimobile-flashcards/id373493387) is the official iOS app. It's a paid app, and purchases help fund Anki's development.

You can study on your phone and keep your cards in sync with your computer using AnkiWeb.

## Syncing with AnkiWeb

[AnkiWeb](https://ankiweb.net/) is a free service that keeps your cards in sync across your devices. You can also study online there.

1. Create a free account at <https://ankiweb.net/>.
2. In Anki on your computer, click the **Sync** button at the top right (or press **Y**) and sign in.
3. The first time, Anki asks whether to **Upload** or **Download**. If your cards are on this computer and your AnkiWeb account is empty, choose **Upload**. If your cards are already on AnkiWeb from another device, choose **Download**.
4. On your phone, sign in to the same AnkiWeb account and sync.

After that, Anki syncs automatically when you open or close your collection. Use one AnkiWeb account per person.

## If something goes wrong

The official docs have troubleshooting pages for installation and startup problems: <https://docs.ankiweb.net>. Older Anki versions are on the [releases page](https://github.com/ankitects/anki/releases).

---

Sources checked on December 27, 2026: [apps.ankiweb.net](https://apps.ankiweb.net), [Windows install guide](https://docs.ankiweb.net/platform/windows/installing.html), [macOS install guide](https://docs.ankiweb.net/platform/mac/installing.html), [Linux install guide](https://docs.ankiweb.net/platform/linux/installing.html), and [Syncing with AnkiWeb](https://docs.ankiweb.net/syncing.html).
