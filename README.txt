QUESTGORILLAGUARD 18.6.5 - WINDOWS x64
Extract the entire ZIP, then open QuestGorillaGuard.exe. Keep the adb/ folder
beside it. The EXE embeds the updated, signed v18.6 headset APK (version code 22).
Use Update in the checker if it reports an older headset app. Update leaves the
app installed and preserves its data. A separate copy of the signed APK is
included for manual use.
Source code and build instructions are in source/README.txt.

CONNECTING
Enable Developer Mode on your own/authorized Quest and connect it by USB to
this PC. Approve USB debugging in the headset. Keep Wireless ADB enabled and
both devices on the same trusted local network. Wait for the checker to confirm
that the wireless scan is active before unplugging USB. A real connection gap is
still flagged; the checker attempts to recover the link. Turn wireless debugging
off when finished. If Wi-Fi is unavailable, turn Wireless ADB off for USB-only.

FIRMWARE FALSE POSITIVE
The firmware parser now recognizes the exact release-signing combination shown
on the user's headset (user, abl_signing_keys:release, amss_signing_keys:release,
release-keys). Explicit test/dev/debug signing tags, non-user builds, or other
integrity mismatches still warn. Unrecognized tags are compatibility findings,
not proof of test firmware. No headset firmware was changed, flashed or unlocked.
End any previous check and start a fresh one to see the new result.

OPTIONAL REVERSIBLE QUARANTINE
1. Start an authorized check, with the actual headset connected by USB or a
   verified wireless handoff from the cable. Close Gorilla Tag.
2. On the checker's Settings page, enable Quarantine known standalone tools and
   confirm the prompt. Only enable it on equipment you have permission to alter.
3. The checker independently lists a narrow set of recognized standalone tools
   in the root of /data/local/tmp. It moves only regular, single-link, shell-owned
   ELF tool binaries with specific known names that pass the idle-process checks.
   It moves them into /data/local/tmp/.questguard-quarantine-v1 (0700). It does
   not delete files, overwrite destinations, move game or system files, uninstall
   apps, modify private app data, or attempt to move unknown user files. A
   quarantined file remains a finding in the current check.
4. To reverse it, close the game, connect the authorized headset, start a check,
   and use Restore quarantined tools in Settings. Confirm the prompt; automatic
   quarantine is disabled. Already-present original files are not overwritten.
   If it reports skips or conflicts, inspect the files manually with the owner.
   The vault is local to the headset, not uploaded to the PC or network.
5. Quarantine permission resets when a check ends or the connection is lost.
   The checker cannot prove that every third-party file is unused. Ambiguous,
   in-use, inaccessible, protected, or unrecognized files are left untouched.

Inventory handling: an oversized ADB tool-folder inventory is reported as
incomplete instead of claiming the remaining files are definitely a cheat.
The existing scan still flags specific suspicious files it actually observes.
The independent quarantine scan prioritizes eligible known filenames even if
that ordinary inventory is over its budget. Normal Meta apps such as Help Center
are not quarantined.

VALIDATION
20 Rust library tests and the Android scanner regression passed. The APK
signature and manifest were verified. No live headset scan or multiplayer test was performed. Review any warning before taking action.

Third-party notices: LICENSES.txt and adb/NOTICE.txt.
