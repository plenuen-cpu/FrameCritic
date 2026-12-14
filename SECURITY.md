# Security policy

## Scope

Report vulnerabilities involving local inference, authenticated loopback HTTP, model integrity, native processes, photo handling, exported reports or the build and release pipeline.

## Reporting

Use GitHub private vulnerability reporting if enabled: https://github.com/plenuen-cpu/FrameCritic/security/advisories/new . If unavailable, open a minimal issue requesting a private reporting channel without disclosing exploit details, credentials or personal images.

Include the affected version, device/OS, reproducible steps, expected and actual behavior, and impact. Use synthetic images. Do not upload private photos, tokens, unredacted logs or model files.

## Supported builds

The project is in development and currently distributes debug-signed prereleases. Security fixes will be evaluated against the latest maintained build; there is no guaranteed support period or response SLA.

## Privacy and limitations

The documented inference path is local; the app uses authenticated loopback HTTP. This is not an independent security audit. Follow docs/VALIDATION.md for tested and untested behavior. Avoid using sensitive photos until relevant device and privacy checks are complete.
