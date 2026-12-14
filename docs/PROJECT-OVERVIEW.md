# FrameCritic — local Android photo critique

FrameCritic combines on-device aesthetic assessment, computer vision and multimodal language models to provide Korean-language photo feedback. It is implemented with Kotlin, Jetpack Compose and native inference components. The documented pipeline uses NIMA, OpenCV, MediaPipe EfficientDet-Lite0, SmolVLM2 and Qwen2.5.

The design keeps photo analysis local, with authenticated loopback communication rather than remote inference. Scores are heuristic, not objective artistic judgments. The project documents model provenance, scoring and validation limitations, and provides prerelease artifacts and build instructions.

Start with the [README](../README.md), [release artifacts](https://github.com/plenuen-cpu/FrameCritic/releases), [contribution guide](../CONTRIBUTING.md), [security policy](../SECURITY.md) and [proposed roadmap](ROADMAP.md).

Host CI smoke tests and Android device testing are distinct. Physical-device performance and real-photo quality remain to be validated; see [validation](VALIDATION.md). The original code and documentation use the [MIT License](../LICENSE). See [third-party terms](LICENSING-REVIEW.md) for models and runtime components.
