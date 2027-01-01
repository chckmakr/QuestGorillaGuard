# QuestGorillaGuard
QGG 
# Quest Checks

Anti-cheat checks for Meta Quest headsets, made with Gorilla Tag in mind. A Windows app runs the check, and a headset app (shown as **Headset Check**) reports from the player’s side.

Not affiliated with Meta or Another Axiom.

## Downloads

| File | Runs on | What it is |
|---|---|---|
| [QuestGorillaGuard.exe](downloads/QuestGorillaGuard.exe) | Windows PC | The checker’s app (version 15) |
| [QuestChecksOnRoids.apk](downloads/QuestChecksOnRoids.apk) | Quest | The headset app (version 15) |

Keep both files in the same folder. The PC app looks for the APK under that exact name.

## What gets checked

**Headset app**
- Cheat tools, value editors, mod loaders, hooking libraries and root managers
- Sideloaded or modified apps, and mod or script files in shared storage
- Changed headset settings, such as refresh rate, resolution and performance levels
- USB and wireless debugging, and apps that can remap buttons

**PC app (needs ADB)**
- Running programs, including tools attached to the game
- Other computers or apps controlling the headset
- Boundary, height offset, button remapping and frame rate problems
- VPNs and other things that can slow or cut the connection
- A controller button and height test

## What the PC app can change

While a check is running with ADB, it can put settings back to legal values, apply maximum legal settings, and close third-party apps. It can turn on wireless ADB (port 5555) and turns it off when the check is ended. If the PC app closes unexpectedly, restart the headset.

## Privacy

**Only run a check with someone you trust.**

- The report includes system settings, installed app names, script and mod file names, signs of cheating tools, and the headset’s Wi-Fi address.
- It goes directly over the same Wi-Fi, or through the public relay `broker.hivemq.com`, encrypted with a key made from the pairing code.
- The headset app sends nothing until you choose Pair, Send or live view.
- The PC app saves its logs in Documents and its settings in `AppData\Roaming\HeadsetReceiver`.

## How to use it

1. Open the PC app. It needs `adb.exe` (from SideQuest or Android platform-tools).
2. Plug in the headset, allow USB debugging, and install the headset app from the PC app.
3. Type the PC’s pairing code into the headset app and press **Pair with computer**.
4. Read the results, then press **End check**.

## Limits

A clean result does not prove someone is not cheating. Look yourself for longer sticks or grips, another person playing, and well-hidden cheats.

See [SCAN.md](SCAN.md) for the file review and [SHA256SUMS.txt](SHA256SUMS.txt) to verify downloads.
