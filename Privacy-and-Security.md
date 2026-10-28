# Privacy and Security

Local chat and image conversion use local components. Web search, external links and optional downloads contact external services. Local-first does not mean every feature is offline.

- Keep inference endpoints on loopback unless you have designed appropriate authentication and network protection.
- Activate microphone capture explicitly. Review transcriptions before submitting commands.
- Treat model output, screenshots, web pages, document content and extracted binary strings as untrusted data.
- Preserve file/application scopes and approval before consequential changes. No agent may grant itself new permissions.
- A temporary directory is not a sandbox. Untrusted execution must fail closed when suitable isolation is unavailable.
- Do not disable Defender, firewall or Windows warnings to make setup succeed.
- Current preview installers are unsigned. Signing application preparation is not a signing certificate.

Use [private GitHub vulnerability reporting](https://github.com/Alsehli/YOEAI/security/advisories/new) for sensitive reports. Do not post secrets, private conversations or other people's files in public issues.

[Security policy](https://github.com/Alsehli/YOEAI/blob/main/SECURITY.md) · [Privacy](https://github.com/Alsehli/YOEAI/blob/main/PRIVACY.md) · [Code signing](https://github.com/Alsehli/YOEAI/blob/main/CODE-SIGNING.md) · [[Home]]
