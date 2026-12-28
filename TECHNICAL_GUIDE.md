# Bee Swarm Companion — Technical Guide

Last documented: 28 December 2026

## Hosting and source
- Git repository: `coolbeans12-lab/bee-swarm-companion-`
- Default branch: `main`
- Hosting: GitHub Pages
- Entry page: `index.html`
- Public website: https://coolbeans12-lab.github.io/bee-swarm-companion-/

The current app is a static, browser-based website. It has no project-owned backend or database.

## Browser storage
The app uses browser `localStorage` for device-local state. Known keys include:
- `bss_honey_billions` — honey balance in billions, retaining decimal precision.
- `bss_honey` — legacy formatted honey value retained during migration.
- `bss_last_quest_scan_notes` — most recent editable OCR text.
- `bss_detected_quest_objectives` — confirmed objective suggestions.

Local storage is scoped to the browser/device and is not cloud sync. Clearing site data or changing browsers/devices may remove or make this data unavailable. Avoid logging stored values in diagnostics.

## Artwork
Artwork is stored in the repository under:
- `assets/bees/`
- `assets/npcs/`

Use relative local paths for hosted assets. Earlier external image-hosting attempts failed on the owner's iPhone; do not reintroduce those broken external image URLs.

## Smart Quest Scanner
- The user selects an image or captures one using the device camera input.
- The image preview and OCR processing occur in the browser.
- Tesseract.js v5 is loaded from jsDelivr when needed; OCR requires network access to load the library/language data.
- Image enhancement and resizing are applied before OCR.
- A reusable English OCR worker improves repeat-scan speed.
- Recognised text is editable and can be saved locally.
- A first-pass parser suggests objectives and progress from text; it is not a reliable full game-state interpreter.
- The user must review and confirm suggestions.
- The screenshot is not uploaded by this workflow.
- No video scanning, backend AI, or ChatGPT API connection exists.

## Developer diagnostics
The diagnostics panel creates a report only when the user requests it. It includes technical environment and feature-health information, scan status/duration, generic interaction summaries, and recent errors where available. The refined activity logging avoids recording visible labels and stored values. The report is copied by the user and is not automatically transmitted.

## Development workflow
- Use a feature branch for a discrete change.
- Inspect the current `main` version before editing.
- Keep changes focused and preserve existing local-storage keys unless a deliberate migration is planned.
- Test on mobile Safari where possible.
- Open a pull request for review or merge routine low-risk changes under the owner's standing authorisation.
- Do not claim a change is live until it is merged and GitHub Pages has deployed it.
- Obtain approval before paid services, major privacy/security changes, monetisation, or changes to personal-data handling.

## Public repository warning
The repository and GitHub Pages site are public. Never commit passwords, access tokens, private player records, or other secrets. The current personal-development site is not a private website merely because its data is stored locally.
