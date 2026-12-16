# Tron — fork notes (Nemotron Speech Streaming EN)

**Tron** is priya's own repository and fork of
[anomalyco/hex](https://github.com/anomalyco/hex) at upstream commit
`7aed873` (MIT License, Copyright (c) 2026 Christopher Langton; see
`LICENSE` — the upstream copyright and permission notice are retained
there as the MIT license requires). The app code inside still identifies
as Hex for now (same settings/model folders, so it reuses downloads);
renaming the product identity is future work on this repo.
It exists to make NVIDIA's **Nemotron Speech Streaming EN 0.6B**
(`nvidia/nemotron-speech-streaming-en-0.6b`, cache-aware FastConformer-RNNT,
English only) a first-class Hex catalog model next to Parakeet Unified
English, reusing Hex's audio capture, hotkeys, HUD, paste, settings, and
the transcribe.cpp Vulkan runtime instead of rebuilding a dictation host.

## Changes on this branch (`nemotron-streaming-en`)

- `src/transcription/artifacts.rs`: pinned Q8_0 GGUF artifact
  (`handy-computer/nemotron-speech-streaming-en-0.6b-gguf` @ `7df420c`),
  architecture `parakeet`, variant `nemotron-speech-streaming-en-0.6b`.
- `src/transcription/models.rs`: `TranscriptionModelId::NemotronSpeechStreamingEn`
  (wire name `nemotron_speech_streaming_en`) + stable-name, streaming-variant,
  and vocabulary-bias tests.
- `src/transcription/definitions.rs`: catalog entry — English only, streams,
  no language hint/detection, LibriSpeech test-clean WER 2.31% (transcribe.cpp
  published Q8_0 figure). Its GGUF carries the cache-aware
  `att_context_size_choices` menu `[13, 6, 1, 0]`, which Hex's existing
  stream-tuning already understands (see `stream_tuning.rs` tests).
- `src/transcription/model_benchmarks.rs`: benchmark record for the picker.
- `src/rune_ui/picker/facts.rs` + `src/desktop/i18n/*`: picker blurb in every
  interface language.
- `docs/specs/local-transcription-service.md`: model-id union updated.

Not yet flipped: Parakeet Unified English remains the default/recommended
English model pending a same-machine benchmark (streaming latency to first
word, release-to-paste latency, and WER on the owner's voice). The fork goal
is to make Nemotron the default if it wins that test; see the benchmark
notes in the commit history.

## Building on Windows (x86_64)

```powershell
winget install --id Kitware.CMake --exact
winget install --id KhronosGroup.VulkanSDK --exact
# Visual Studio 2022 with the C++ workload provides MSVC for ggml/transcribe.cpp.
cargo build --release --bin hex
target\release\hex.exe model install nemotron_speech_streaming_en
target\release\hex.exe model use nemotron_speech_streaming_en
```

The transcribe.cpp Vulkan backend needs the Vulkan SDK at build time
(`.cargo/config.toml` pins the shader-type subset; this model's Q8_0 tensors
stay inside it).

## Licensing

Hex itself: MIT (see `LICENSE`). Nemotron Speech Streaming EN weights:
NVIDIA Open Model License (the pinned GGUF repository ships the licence and
notice). Parakeet and other catalog models keep their own upstream licences
as recorded in `THIRD_PARTY_NOTICES.md`.
