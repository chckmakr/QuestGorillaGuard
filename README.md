# QuestGorillaGuard

Anti-cheat checks for Meta Quest headsets, made with Gorilla Tag in mind. Not affiliated with Meta or Another Axiom.

## Download v18.6.5

[Download the Windows x64 package](https://github.com/chckmakr/QuestGorillaGuard/releases/tag/v18.6.5).

Extract the entire ZIP, then open `QuestGorillaGuard.exe`. Keep the supplied `adb/` folder beside the executable. The Windows app embeds the original signed v18.6 Quest APK (version code 22); a separate copy is included for manual installation. Use **Update** in the checker if it reports an older headset app.

See [usage and connection instructions](README.txt) and [release changes](V18.6-CHANGES.md). Only check equipment you own or have permission to inspect. A clean result does not prove that someone is not cheating.

## Source and build

- [Download the full source archive](QuestGorillaGuard-v18.6.5-source.zip?raw=true). Extract it to read `source/README.txt`, the Windows Rust source in `source/exe/`, and the Quest Java source in `source/apk/`.
- [Build verification](BUILD-VERIFICATION.md)
- [Package checksums](SHA256SUMS.txt)

After extracting the source archive, the Windows release is built with Rust 1.99.0 and Visual Studio C++ build tools:

```powershell
cd source/exe
cargo +1.99.0 fetch --locked --target x86_64-pc-windows-msvc
cargo +1.99.0 test --release --locked --offline -p checks --lib
cargo +1.99.0 build --release --locked --offline -p quest-checks
```

The executable is `source/exe/target/release/QuestGorillaGuard.exe`. Distribute it with the verified ADB files from the Windows package. The signed APK in `source/apk/QuestGorillaGuard.apk` is embedded during compilation.

Rebuilding and signing a changed Quest APK requires its original private signing key. Private keys are not included in this repository.

## Notices

See [LICENSE](LICENSE), [third-party notices](LICENSES.txt), and the font license `source/exe/OFL.txt` in the source archive. Google's ADB notices are included in the downloadable package. The previous repository README is preserved [here](README-previous.md).
