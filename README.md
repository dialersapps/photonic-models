# Photonic model files

Model files downloaded on demand by the Photonic Audio Painter Android app. Each release attaches the files; the app pins the release tag and checks every file's SHA-256.

## voicemask-v1

| File | What | Derived from | License |
|---|---|---|---|
| `openvoice_v2_converter_fp32.tflite` | OpenVoice v2 tone-colour converter for LiteRT (GPU), fixed 4 s windows (344 frames), noise as an input | [myshell-ai/OpenVoice](https://github.com/myshell-ai/OpenVoice) v2 via [TigreGotico/voiceclonnx-openvoice-v2](https://huggingface.co/TigreGotico/voiceclonnx-openvoice-v2), converted with onnx2tf | MIT |
| `chatterbox_flow_encoder.onnx` / `_int8.onnx` | Chatterbox VC: speech tokens + speaker -> mu, spks, cond | [ResembleAI/chatterbox](https://huggingface.co/ResembleAI/chatterbox) (S3Gen), re-exported from PyTorch | MIT |
| `chatterbox_cfm_estimator.onnx` / `_int8.onnx` | Chatterbox VC: one flow-matching step (the caller runs the 10-step loop) | same | MIT |
| `chatterbox_hift_vocoder.onnx` | Chatterbox VC: 80-band mel -> 24 kHz waveform | cut from [onnx-community/chatterbox-ONNX](https://huggingface.co/onnx-community/chatterbox-ONNX) `conditional_decoder.onnx` | MIT |

The Chatterbox speech encoder is mirrored in mirror-v1.

## mirror-v1

Unchanged copies of the third-party files the app downloads (same bytes and SHA-256 as upstream). The app tries this mirror first and falls back to the original host.

| File | Upstream | License |
|---|---|---|
| `htdemucs_fp16weights.onnx` | [StemSplitio/htdemucs-onnx](https://huggingface.co/StemSplitio/htdemucs-onnx) (Meta Demucs v4) | MIT |
| `htdemucs_6s_fp16weights.onnx` | [StemSplitio/htdemucs-6s-onnx](https://huggingface.co/StemSplitio/htdemucs-6s-onnx) | MIT |
| `htdemucs_ft_vocals_fp16weights.onnx` | [StemSplitio/htdemucs-ft-vocals-onnx](https://huggingface.co/StemSplitio/htdemucs-ft-vocals-onnx) | MIT |
| `openvoice_v2_ref_encoder.onnx`, `openvoice_v2_converter.onnx` | [TigreGotico/voiceclonnx-openvoice-v2](https://huggingface.co/TigreGotico/voiceclonnx-openvoice-v2) @34d010c | MIT |
| `chatterbox_speech_encoder_q8.onnx` | [TigreGotico/voiceclonnx-chatterbox](https://huggingface.co/TigreGotico/voiceclonnx-chatterbox) @8db57b7 | Apache-2.0 |

## Licences

Every model file here is third-party work or derived from it. [NOTICE](NOTICE) lists, for each release asset, the upstream project, licence, copyright holder and what was changed. The full upstream licence texts are in [LICENSES/](LICENSES/), copied verbatim from the upstream repositories. All are permissive (MIT or Apache-2.0); keep NOTICE and LICENSES/ with any copy of the files.
