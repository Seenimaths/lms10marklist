# Lakshmi Matric Higher Secondary School — Mark Register & Marksheet PWA

**Class:** X - A | **Examination:** Half Yearly Examination - 2026 (`14/12/2026 to 23/12/2026`)  
**Location:** Thiruvathavur

## Features
- **Pre-loaded Student Roster:** All 23 students (11 Boys, 12 Girls) with empty marks ready for entry.
- **Auto Calculation:** Total, Percentage, Grade (`A1` to `E`), Pass/Fail highlight, and Class Rank calculate automatically as you type.
- **100% Offline PWA:** Auto-saves in browser (`localStorage`), works offline after first load, and can be installed on Mobile or PC.
- **Print / Save as PDF:** One-click Print/PDF for the full Mark Register, individual Student Progress Report Cards, or all cards in batch.
- **Excel & CSV Export:** Export directly to Excel (`.xls` with live `SUM` and percentage formulas) or `.csv`, plus JSON Backup/Restore.

## GitHub Pages-ல் Upload செய்து PWA ஆக பயன்படுத்துவது எப்படி?
1. இந்த ZIP கோப்பை Extract செய்யவும்.
2. GitHub-ல் ஒரு புதிய Repository உருவாக்கவும் (எ.கா. `mark-register-pwa`).
3. Extract செய்த அனைத்து கோப்புகளையும் (`index.html`, `manifest.json`, `sw.js`, `icon.svg`, `icon-192.png`, `icon-512.png`, `README.md`) அந்த Repository-ல் Upload / Push செய்யவும்.
4. Repository **Settings → Pages → Build and deployment** சென்று `main` branch (`/ (root)`) தேர்ந்தெடுத்து **Save** கொடுக்கவும்.
5. கிடைக்கும் GitHub Pages URL-ஐ Chrome/Edge பிரவுசரில் திறந்து **Install App** (அல்லது "Add to Home Screen") கிளிக் செய்தால், ஆஃப்லைன் செயலியாக (PWA) சேமிக்கப்படும்.
