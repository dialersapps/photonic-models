# Photonic model files

Model files downloaded on demand by the Photonic Audio Painter Android app. Each release attaches the files; the app pins the release tag and checks every file's SHA-256.

## voicemask-v1

| File | What | Derived from | License |
|---|---|---|---|
| `openvoice_v2_converter_fp32.tflite` | OpenVoice v2 tone-colour converter for LiteRT (GPU), fixed 4 s windows (344 frames), noise as an input | [myshell-ai/OpenVoice](https://github.com/myshell-ai/OpenVoice) v2 via [TigreGotico/voiceclonnx-openvoice-v2](https://huggingface.co/TigreGotico/voiceclonnx-openvoice-v2), converted with onnx2tf | MIT |
| `chatterbox_flow_encoder.onnx` / `_int8.onnx` | Chatterbox VC: speech tokens + speaker -> mu, spks, cond | [ResembleAI/chatterbox](https://huggingface.co/ResembleAI/chatterbox) (S3Gen), re-exported from PyTorch | MIT |
| `chatterbox_cfm_estimator.onnx` / `_int8.onnx` | Chatterbox VC: one flow-matching step (the caller runs the 10-step loop) | same | MIT |
| `chatterbox_hift_vocoder.onnx` | Chatterbox VC: 80-band mel -> 24 kHz waveform | cut from [onnx-community/chatterbox-ONNX](https://huggingface.co/onnx-community/chatterbox-ONNX) `conditional_decoder.onnx` | Apache-2.0 |

The Chatterbox speech encoder is downloaded from TigreGotico/voiceclonnx-chatterbox (Apache-2.0) and is not repeated here.
