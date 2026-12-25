# Loom Bench

A free app for drawing, laying out and building wiring looms, for Mac, Windows, Android and iPhone.

- Over 2,400 plugs in the list, sorted by car brand, with pins and seals where they're known
- Drag from pin to pin to run wires, then set the loom out and enter its real lengths
- See the finished loom, and print the cut list, parts list and pinouts
- Keep track of your own stock
- Connect your phone over your own Wi-Fi, with looms and stock kept the same on both
- Works without the internet, and your looms stay on your own computer and any phone you connect

**[Download the latest version](https://github.com/a1999-ctrl/loom-bench/releases/latest)**

## Install on a Mac

You need macOS 13 or newer.

1. Choose the Apple menu, then **About This Mac**. If the chip is an M1 or newer, download the **Apple silicon** file. If it says Intel, download the **Intel** one.
2. Open the zip, then drag **Loom Bench** into your **Applications** folder.
3. Open Loom Bench. If your Mac blocks it, press **Done**, not Move to Bin.
4. Open **Terminal**, paste this and press Enter:

   ```
   xattr -dr com.apple.quarantine "/Applications/Loom Bench.app"
   ```

5. Open Loom Bench again.

Your Mac blocks it because Apple hasn't approved the app. The command clears the download block on Loom Bench only, and leaves the rest of your Mac's security alone. Only use it on a copy you downloaded from this page. You may need to do it again for each new version.

## Install on Windows

You need 64-bit Windows. This is a first test version, so please report anything that goes wrong.

1. Download the **Windows** zip. Right-click it, choose **Extract All**, then run the **Setup** file inside.
2. If you see "Windows protected your PC", choose **More info**, then **Run anyway**. It shows because the app isn't signed with a paid certificate.
3. Open Loom Bench from the desktop shortcut.

## Use it on your phone

You need version 1.1.1 or newer on the computer, with the phone and computer on the same Wi-Fi.

**iPhone**

1. On the computer, choose **Phone** at the top, then **Turn on**. If it asks about your network, choose Allow.
2. Point the iPhone's camera at the code and open the link in Safari.
3. Tap **Share**, then **Add to Home Screen**.

There's nothing to download. The iPhone version opens from your computer, so the computer has to be awake with Loom Bench open.

**Android**

1. On the phone, download the **Android** file, open it and allow the install. Android warns you because the app isn't from Google Play.
2. On the computer, choose **Phone**, then **Turn on**.
3. Point the phone's camera at the code, open the link, then choose **Open in the app**.

The Android app also works away from the computer, and catches up when both are back on the same Wi-Fi. It's new and hasn't been tried on many phones, so please report anything that goes wrong.

Only turn on **Phone** on Wi-Fi you trust, such as at home.

## Updates

Download the new version and install it over the old one. Your looms are kept.

## Help, missing plugs and sharing looms

The app has its own guides under **Help**. For everything else, [join the Discord](https://discord.gg/DS54y3YYp3).

Check every pin, wire size and fuse against the right diagram for your car before you build. Loom Bench isn't connected with any car or plug maker. Plug photos are used with permission, and the app says who each one is from.
