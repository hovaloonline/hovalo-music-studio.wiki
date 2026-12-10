# Privacy, responsible use and troubleshooting

## Data and privacy

Drafts, preferences, catalog and queue information use local extension storage. Export important data regularly. Do not include private song metadata, credentials or account information in public bug reports. Chrome speech recognition may send voice audio to its own recognition service; permission and consent are required. The extension's voice recognition is not an offline-only implementation.

## Responsible use

**We condemn any use of this software that violates Suno or other services' terms, copyright or access restrictions.** HOVALO Music Studio is independent and is not affiliated with Suno. Only use features permitted by the relevant service and material you have rights to. Accessibility is the project's purpose; it is not an exemption from service terms or rights.

## Common issues

- **Extension does not open:** check the extracted directory contains manifest.json; reload the extension in chrome://extensions/.
- **Microphone unavailable:** check Chrome and operating-system permissions, selected input device and recognition language. Use the editable text field if recognition is unavailable.
- **Unexpected language:** open Settings, select the desired language manually, or choose Automatic to follow Chrome.
- **Missing controls:** expand Settings or Help, widen the side panel, or use the separate-tab workspace.
- **A service integration fails:** service interfaces can change. Stop the operation and use the service's supported interface.
- **MP3 recording error:** the current build uses AudioWorklet. Synthetic audio tests passed at selected bitrates and sample rates; live tab capture is not fully validated.
- **Lost drafts:** restore a saved snapshot, or use previous exports where supported.

## Report an issue

Open [GitHub Issues](https://github.com/hovaloonline/hovalo-music-studio/issues). Include extension version, Chrome version, language, steps to reproduce, expected result and actual result. Remove personal data and credentials. Screenshots are optional.

## Current release status

2.0.0-rc1 is a public pre-release. Automated testing covered startup, navigation, draft persistence, history language switching, selected API checks, text insertion and synthetic MP3 encoding. Full microphone, live service, accessibility and security acceptance remains incomplete. The bundled LAME dependency has separate license notices; no general open-source license for HOVALO-authored code has been selected.

[Back to documentation](Home.md)
