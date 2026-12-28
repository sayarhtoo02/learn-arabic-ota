# Learn Arabic — In-App OTA Data

Public content-only repository for in-app Over-The-Air (OTA) lesson updates in **Learn Arabic** (`arabic_learning_app`).

## Structure
- `manifest.json` — active content version, `min_app_version`, Burmese changelog, per-level lesson counts, and SHA-256 checksums for every file.
- `data/` — JSON lesson datasets (`Level 1`, `Level 2`, `Level 3`, `Arsan Nahwa`, `sharah_mia`).

## How to Publish an OTA Update
1. Edit lesson JSON files inside `arabic_learning_app/assets/data/`.
2. Increment `--version` and run:
   ```powershell
   python tools/build_ota_manifest.py --version 2 --changelog-mm "ပြင်ဆင်မှု အကျဉ်းချုပ်"
   ```
3. Commit and push `ota_dist/`:
   ```powershell
   cd ota_dist
   git add .
   git commit -m "OTA v2"
   git push origin main
   ```
Learners will automatically see the update dot in-app and can download **only the changed files** without reinstalling the APK.
