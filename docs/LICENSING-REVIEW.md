# FrameCritic licensing review

Reviewed 2026-12-14 against source revision 4ce83e2 and the [model manifest](../app/src/main/assets/models/manifest.json).

## Source licensing

The [MIT License](../LICENSE) covers original FrameCritic application code, tests, build scripts and documentation. Include the copyright and permission notice when distributing copies or substantial portions. A copy is in the Android assets for packaged builds.

The grant excludes third-party code, binaries, weights, projectors, datasets, model cards, upstream notices and other third-party assets, including materials fetched during a build. It does not grant rights in third-party names or imply endorsement.

## Model evidence

| Files | Evidence and limitations |
| --- | --- |
| vision.gguf and mmproj.gguf | The [ggml-org revision](https://huggingface.co/ggml-org/SmolVLM2-500M-Video-Instruct-GGUF/blob/ccd7aae53bcb1997355c2f094959e72b3642ce17/README.md) and [original SmolVLM2 card](https://huggingface.co/HuggingFaceTB/SmolVLM2-500M-Video-Instruct) declare Apache-2.0. Preserve attribution for both the model and Q8 conversion. |
| korean.gguf | [Qwen2.5-1.5B-Instruct GGUF](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct-GGUF/blob/91cad51170dc346986eccefdc2dd33a9da36ead9/README.md) declares Apache-2.0. This is the Q4_K_M text model. |
| nima_aesthetic.tflite and nima_technical.tflite | The [bundled conversion card](../app/src/main/assets/licenses/NIMA-conversion-model-card.md) declares Apache-2.0. The [idealo source](https://github.com/idealo/image-quality-assessment) carries Apache-2.0. Verify the original checkpoint grants and any relevant dataset restrictions before redistributing the FP16 files. |
| objects.tflite | The manifest points to Google's EfficientDet-Lite0 int8 v1. The MediaPipe software license alone does not establish the terms for this specific weight file. Obtain model-specific evidence before redistribution. |

## Packaging checks

- Preserve the [third-party notices](../app/src/main/assets/THIRD_PARTY_NOTICES.md) and [license files](../app/src/main/assets/licenses/). Keep the ggml copyright and MIT permission notice with the llama.cpp runtime.
- For Apache-2.0 components, follow [section 4](https://www.apache.org/licenses/LICENSE-2.0#redistribution). Include the license, identify modified files, retain applicable source notices and reproduce relevant NOTICE attributions where supplied.
- Check the resolved AndroidX, Kotlin, OpenCV, TensorFlow Lite and MediaPipe dependencies, transitive libraries and native binaries against the actual release. Verify model hashes and notices in both APK and ZIP. If a grant is unresolved, omit the material or defer distribution.

This review covers source and published license evidence. It does not certify existing release archives, training data or device performance.
