# Loom Bench

A free app for drawing, laying out and building wiring looms, for Mac and Windows.

- Over 2,400 plugs in the list, sorted by car brand, with pins and seals where they're known
- Drag from pin to pin to run wires, then set the loom out and enter its real lengths
- See the finished loom, and print the cut list, parts list and pinouts
- Keep track of your own stock
- Works without the internet, and your looms stay on your own computer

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

## Updates

Download the new version and install it over the old one. Your looms are kept.

## Help, missing plugs and sharing looms

The app has its own guides under **Help**. For everything else, [join the Discord](https://discord.gg/DS54y3YYp3).

Check every pin, wire size and fuse against the right diagram for your car before you build. Loom Bench isn't connected with any car or plug maker. Plug photos are used with permission, and the app says who each one is from.
