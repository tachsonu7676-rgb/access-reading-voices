# Access Reading voice models

Downloadable Piper voice models that the Access Reading Android app fetches at runtime for offline text-to-speech. They are kept here so the app still works if the publisher's copy disappears.

## Files

| File | Voice | Size | SHA-256 |
| --- | --- | --- | --- |
| `en_GB-cori-medium.onnx` | en_GB / cori / medium | 63,221,984 bytes | `2e0a55e140de672aa19b182602b407607bd2e6c35fc6020c0b1516053c02e995` |
| `en_GB-cori-high.onnx` | en_GB / cori / high | 114,219,352 bytes | `470b4dd634c98f8a4850d7626ffc3dfc90774628eeef6605a6dd8f88f30a5903` |

Both are attached to the [voices-v1 release](../../releases/tag/voices-v1) and are byte-for-byte identical to the files published by the Piper project.

## Where these files come from

They are unchanged copies of the Cori models in the `rhasspy/piper-voices` repository on Hugging Face:

- https://huggingface.co/rhasspy/piper-voices/resolve/main/en/en_GB/cori/medium/en_GB-cori-medium.onnx
- https://huggingface.co/rhasspy/piper-voices/resolve/main/en/en_GB/cori/high/en_GB-cori-high.onnx

## Licence

Cori Samuel's LibriVox recordings in NVIDIA's Hi-Fi TTS dataset, used under CC BY 4.0. Distributed as Piper voice models.

## Rebuilding the release

`.github/workflows/publish-voices.yml` downloads both files from the addresses above, checks the SHA-256 values in this README, and uploads them to the `voices-v1` release.
