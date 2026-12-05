# Intergentum on Android (Snapdragon 8 Gen 2 / Gen 3), unofficial fork

Fork of https://github.com/VBDUnit/intergentum pinned at upstream commit e7f22f05 (Dec 1 2026). Not affiliated with the author. Alpha software. UNTESTED on a phone.

## What this branch changes
- Removes every prebuilt native binary (microimg .so/.dll/.dylib, h264dec .so/.dll). Upstream ships no source or hashes for them, and none are built for Android arm64 anyway (only x86_64 Linux, so they would never load on a phone). The code falls back when a binary is missing (see `_load_native` / `_load_core`). Image and video work will be slower or limited.
- Regenerates `modules_table.toml` with upstream's own `tools/modules_table.py` so the file manifests match the stripped tree. Without this the kernel refuses to load the documents/images/video_audio modules (`modules.integrity_failed`).
- Nothing else is modified.

## First boot (verified 2026-12-05, Linux x86_64, CPython 3.12)
- `python3 -m launch.main` boots the kernel and loads every module with no integrity errors and no crash, then exits cleanly (~3 s, headless, stdin closed).
- The files module runs for real: it creates `~/Documents/Intergentum/` with readme.md, poems.md and sample.csv.
- Before the `modules_table.toml` regeneration the same run failed with `modules.integrity_failed` on documents, images and video_audio (the removed binaries were still listed).
- Not yet run on a phone or under Termux; Android-specific restrictions (process isolation, watchers) are still untested.

## Run (Termux, F-Droid build, not the Play Store one)
    pkg install python git        # needs Python 3.11 or newer
    git clone -b build/android-termux-e7f22f0 https://github.com/azjhf-dev/intergentum
    cd intergentum && sh launch.sh

## Honest limits
- Runs on the phone CPU (Snapdragon 8 Gen 2/3 cores). The Hexagon NPU and the ISP are not used: the ISP is fixed-function camera hardware and the NPU cannot run an agent runtime.
- Upstream's sandbox, process isolation (prctl, Linux-specific) and watchers were designed for desktop Linux/macOS/Windows. Android's restrictions on Termux may break parts. Unknown.
- It is an agent runtime with shell and network access. Run it with no secrets on the phone, ideally a spare device.
- Local model inference is separate: point it at a server (api endpoint) rather than running models in Termux.
