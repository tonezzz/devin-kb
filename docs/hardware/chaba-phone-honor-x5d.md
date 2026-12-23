# chaba-phone — Honor X5d (NAA-LX2) capability notes

Device: HONOR NAA-LX2 (X5d), serial AUMKBB6405107043, tailnet `chaba-phone` (100.92.65.6).
Chip: MediaTek MT6768 / Helio P35 (octa-core Cortex-A53, Mali-G52), 4 GB RAM, 64 GB storage.
OS: Android 15 / MagicOS 9.0.0.354. Added to fleet 2026-12-18; native app "Chaba App" v0.4.0
(repo github.com/tonezzz/chaba-phone). Canonical live state: MDDB `chaba-phone/device-state`.

This file records measured capability so the NEXT phone doesn't re-run the same experiments.
Numbers below are measured on-device, not spec-sheet.

## Audio/VAD benchmarks (measured 2026-12-23, Termux python3.14)

Test corpus: 12 English utterances (~2s each) + 2s silence gaps = 52.4s PCM16/16kHz mono,
looped x20 = 17.5 min of audio through the VAD.

| Engine | Runs on P35? | CPU cost | Speech detection (agg0/agg3) | Notes |
|---|---|---|---|---|
| webrtcvad 2.0.10 (pip, builds from source in Termux) | YES | **~3900x realtime** — 17.5min audio in 0.27s wall ≈ 0.003% of one core continuous | 43.5% / 39.8% frames flagged (corpus is ~46% speech) | Essentially free. Aggressiveness 0-3 tradeoff: 0 = most sensitive, 3 = fewest false positives. Needs `setuptools<81` for pkg_resources on py3.14 |
| energy-VAD (RMS>500, pure python) | YES | ~0.4% of realtime in python loop; trivial in native | 33% frames — misses quiet speech | Only useful as a pre-filter before webrtcvad |
| pvporcupine 4.0.3 (pip) | **NO in Termux** — `ValueError: Unsupported system 'Android'` | n/a | n/a | Picovoice ships no bionic/Android pip binaries. Works ONLY inside the Android app via their Android SDK (.so arm64). Needs free Picovoice Console AccessKey. P35-class is Porcupine's target device class — CPU will be fine |
| openWakeWord / Silero VAD (tflite/onnx) | untested — same native-lib problem in Termux; possible in-app via TFLite | est. moderate | n/a | Heavier than Porcupine for the same job; skip unless Porcupine rejected |
| Server-side VAD (stream PCM/opus to idc03) | YES — already proven (OPS-3000 spike + v0.4.0 PTT) | streaming cost only; server does VAD | n/a | Zero on-device ML. Requires network. The "armed-listen" UX (OPS-3088 direction) makes this viable: arm by touch -> stream continuously -> server endpoints |

### Recommendation recorded
- VAD gate for OPS-3129: **webrtcvad** — proven free on this SoC, same C library exists for
  Android (WebRTC Android SDK or JNI the same code). Keep energy-VAD as optional pre-filter.
- Wake-word: **armed-listen + server VAD first** (no key, no SDK); Porcupine only if truly
  hands-free always-on is required. Decision card: OPS-3088.
- TTS-echo guard is mandatory in ALL paths: mic muted during playback
  (ssot.learning.speaker-id-tts-echo.2026-10-03 — phone spoke to itself ~midnight 2026-12-23).

## Resource envelope (measured)

- RAM: 3.8 GB total, ~1.9 GB available with full Termux stack + Chaba App running. No pressure.
- "Load average ~16" is Android-wide thread count, NOT our stack — actual CPU ~0% idle.
  Don't misread it as overload.
- Termux python3.14 builds C extensions fine (webrtcvad, setuptools). pip works.
- ffmpeg pkg is BROKEN on this install (libx265 symbol mismatch) — use `opus-tools`
  (opusdec/opusenc) for audio conversion instead. `pkg install opus-tools` works.

## What does NOT work / gotchas

- pvporcupine, onnxruntime, tflite-runtime: no Termux wheels (bionic vs manylinux).
- Android blocks background cam/mic — only foreground-service app (Chaba App) can.
- FBE: first unlock after every reboot is mandatory before ANY app background-start works.
- Honor PowerGenius CachedFreezerManager freezes the whole Termux UID on sleep —
  runbook: chaba repo `docs/kb/android-honor-freezer-recovery.md`; remote thaw via
  idc03 `phone-watchdog.sh` v3.11+ (adb poke + terminal injection, self-heals).
