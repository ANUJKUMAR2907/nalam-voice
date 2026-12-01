# Nalam Voice — Virudhunagar Rural PHC Voice Booking Assistant

A zero-dependency, offline-ready voice & text appointment booking assistant designed for rural Primary Health Centres (PHCs) in **Virudhunagar District, Tamil Nadu**.

## Key Features
- **3-Turn Voice & Text Booking Flow**: Captures health need & preferred day, matches the nearest open PHC slot (`M. Pudupatti PHC`, `Watrap PHC`, `Srivilliputtur Rural PHC`, `Kariapatti PHC`), and confirms with a `VR-xxx` token and basic-phone SMS receipt.
- **Automated Offline QR Pass Generator**: Zero-dependency Version 4-L inline SVG QR pass (`NALAM|...`) persisted in `localStorage`, complete with a **Simulate PHC Desk Scan** (`CHECKED_IN`) workflow.
- **Priority-0 Emergency Triage (108)**: Detects cardiac, respiratory, snakebite/rural trauma, heavy bleeding, seizure/fainting, and maternal emergencies across 6 Indian languages + Tanglish, halting routine booking and surfacing a clickable `tel:108` alert.
- **2-Strike Staff Desk Fallback**: Automatically routes unclear speech or consecutive mic errors to the Staff Booking Desk queue for manual token assignment.
- **Offline Voice Synthesis Fallback**: Uses Web Speech API when available and seamlessly falls back to Web Audio API cues and visual captions offline.
- **Accessibility & Follow-Up**: Includes an `A+ Contrast` high-contrast/large-text toggle and offline-persisted Medication & Follow-Up Reminders.

## Quick Start
Open `index.html` directly in any modern browser, or serve locally:
```bash
python -m http.server 8765
```
