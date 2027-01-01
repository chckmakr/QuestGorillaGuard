# Build verification: QuestGorillaGuard v18.6.5

Built from the supplied QuestGorillaGuard-v18.6.5-with-source.zip on 2027-01-01.

- Rust 1.99.0 (b940084d7 2026-09-28), Cargo 1.99.0.
- Windows x64 MSVC target; Visual Studio 18 Community C++ build tools.
- Locked dependencies fetched for x86_64-pc-windows-msvc.
- Release-mode Rust library tests: 20 passed, 0 failed.
- Windows release compilation: passed, with --locked --offline.
- PE header confirms an AMD64 Windows executable; product version 18.6.5.
- Standalone Java NamesRegression: 20 equivalence cases and 2 file classification cases passed.
- The original signed Quest v18.6 APK was embedded unchanged. The APK was not rebuilt or re-signed.
- The APK and all three bundled ADB binaries match the SHA-256 fingerprints pinned in source/exe/core/src/kinds.rs.
- No live Quest headset scan or in-game test was performed. The rebuilt GUI was not launched.

Executable SHA-256: `f4184b9130a42cd91456bbbb3ca771ce47d27a26fffb8c18257a73871652d55d`

Signed APK SHA-256: `e7729e73133f54a75fd191e15c02d152d79e5f4d65e3f88c4566a11ad41a7b61`

## Commands run

```powershell
cd source/exe
cargo +1.99.0 fetch --locked --target x86_64-pc-windows-msvc
cargo +1.99.0 test --release --locked --offline -p checks --lib
cargo +1.99.0 build --release --locked --offline -p quest-checks
```

```powershell
javac --release 8 -encoding UTF-8 -d work/java-tests source/apk/src/q/check/Names.java source/apk/tests/q/check/NamesRegression.java
java -cp work/java-tests q.check.NamesRegression
```

Application source files were preserved unchanged. Documentation and packaging were added. Private signing keys and build caches are excluded.
