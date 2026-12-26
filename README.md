# Offspoken downloads

Installers and voice models for [Offspoken](https://offspoken.com), the Windows app that turns speech, files and meetings into text on your own computer.

- **Download the app:** [latest installer](https://github.com/Sincron-IA/offspoken-downloads/releases/latest/download/Offspoken-Setup.exe)
- **`vozes-1`:** backup copy of the voice models. Offspoken downloads them during setup and checks every file against a fixed SHA-256.

## Model credits

| File | Source | Licence |
|---|---|---|
| `tdt-0.6b-v3-q8_0.gguf` | [nvidia/parakeet-tdt-0.6b-v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) | CC BY 4.0 |
| `nemotron-3.5-asr-streaming-0.6b-q8_0.gguf` | [nvidia/nemotron-3.5-asr-streaming-0.6b](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b) | [OpenMDW 1.1](https://openmdw.ai/license/1-1/) |
| `nemotron-3-diarization-q8_0.gguf` | [nvidia/Nemotron-3-Diarization](https://huggingface.co/nvidia/Nemotron-3-Diarization) | [OpenMDW 1.1](https://openmdw.ai/license/1-1/) |
| `wespeaker-resnet34-voxceleb.gguf` | [WeSpeaker](https://github.com/wenet-e2e/wespeaker) | CC BY 4.0 |

Converted to GGUF by the [parakeet.cpp](https://github.com/mudler/parakeet.cpp) project. The files here are unchanged copies.
