# Troubleshooting

## MSVCP140.dll or VCRUNTIME140.dll is missing

Install or repair the **official Microsoft Visual C++ x64 Redistributable**, then restart the app. Do not download loose DLLs from third-party sites. The full Visual Studio IDE is not required. [Official Microsoft guide](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist).

## Model does not load or belongs to another installation

Read the actual loading details. Verify the configured backend, model path, available RAM/VRAM and ownership. Do not stop another installation's active inference or delete its records as a workaround. Stop the model through its owning launcher before switching where needed. A running listener does not prove it matches the selected mode.

## Optional voice/image/video engine unavailable

Check that component's runtime, dependencies, model files and license. The core installer does not provision every optional engine. Record the error and edition/version. Do not reinstall all models to fix a missing adapter.

## Chrome extension cannot read a page

Use an ordinary website and invoke the extension on that tab. Chrome internal pages and protected browser/store surfaces are restricted. Review the requested site permission; do not bypass browser access controls.

## Report a reproducible problem

Use [bug report templates](https://github.com/Alsehli/YOEAI/issues/new/choose). Include edition, build, Windows/GPU/driver version, expected versus actual behavior and exact steps. Redact logs and screenshots. Report vulnerabilities privately, not as public bugs.

[[Installation]] · [[Privacy and Security]] · [[Home]]
