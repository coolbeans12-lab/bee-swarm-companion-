# Bee Swarm Companion — Project Status

Last documented: 28 December 2026

## Project
- Repository: https://github.com/coolbeans12-lab/bee-swarm-companion-
- Website: https://coolbeans12-lab.github.io/bee-swarm-companion-/
- Current working branch for this documentation: `project-documentation`; the default branch is `main`.
- The repository and GitHub Pages website are currently public.

## Current implementation
- Honey balance and hive-size controls, saved in the browser.
- Honey-and-blue visual theme.
- Locally hosted artwork for four Blue Hive bees and five NPCs.
- Beesmas screenshot scanner with camera capture, local OCR, editable recognised text, and first-pass objective suggestions.
- Local developer diagnostics with privacy-safer event summaries.

## Current scanner limitations
- OCR is a transcription aid, not guaranteed to read every screenshot correctly.
- Objective detection is a first-pass suggestion; users must review and confirm it.
- Confirmed scan results do not automatically change the main quest tracker.
- Video scanning and AI-powered interpretation are not implemented.
- OCR library loading requires an internet connection.

## Immediate next check
Refresh the site on the iPhone and test the latest diagnostics update. Copy and share the diagnostic report if further troubleshooting is needed. The report is user-initiated; it is not automatically sent to a server.

## Outstanding work noted
- Find and locally host a suitable Bee Bear portrait.
- Review the tighter Polar Bear portrait crop for visual consistency.
- Continue improving quest objective detection based on real screenshots and user feedback.
- Consider video-frame scanning only after the screenshot workflow is dependable.
- Build a separate public-facing product site when the private development workflow is ready; keep player data separated.

## Data and privacy
Player values and scanner notes are stored in browser local storage on the device. They are not cloud-synchronised by the current static site. Do not put personal player data, credentials, API keys, or secrets in this public repository.
