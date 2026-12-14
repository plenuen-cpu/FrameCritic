# Contributing to FrameCritic

FrameCritic is an Android photo critique application focused on local inference and transparent scoring. Contributions and bug reports are welcome for maintainer review.

## Getting started

Read [README](README.md), [model provenance](docs/MODELS.md), [scoring](docs/SCORING.md) and [validation](docs/VALIDATION.md). Use JDK 17, Android SDK 35 and NDK 28.2.13676358. Follow the README for fetching verified weights and preparing the runtime. Do not commit large model binaries or private photographs.

## Changes

Open an issue for substantial changes. Keep pull requests focused, explain the problem and include reproducible tests where possible. Separate host smoke tests from physical-device results. For scoring changes, describe the effect on raw NIMA, confidence coverage and persona calibration. For dependency changes, record upstream sources, licenses and pinned hashes.

Run relevant Kotlin unit tests, Android lint and build checks. Record commands, results and skipped tests. Never invent validation results. Use synthetic or properly licensed fixtures and remove personal metadata from examples.

Please do not submit code, model weights or images unless you have permission to share them. Repository-wide licensing remains under review; public visibility is not a grant of redistribution rights. Contributions are subject to maintainer review and applicable licenses.
