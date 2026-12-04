# RoundsAdaptive v0.1
Research prototype, developed for JChan. No clinical deployment or accuracy validation. Use synthetic or appropriately de-identified authorized notes only.

## Deploy
Create a separate GitHub repository `RoundsAdaptive`. Upload all files in this directory to the repository root (not the ZIP). Settings > Pages > Deploy from a branch > main > / (root) > Save. Open the published HTTPS URL on your phone. No build or server required. Local desktop test: `python3 -m http.server 8000` in this directory, then open http://localhost:8000.

## Use
Initialize semantic engine (downloads MiniLM and WASM runtime). Load synthetic note; classify; review every span, correct labels, split mixed statements at cursor, and select only verified de-identified spans to learn. Click Learn selected reviewed spans. Build census draft, edit all 13 fields and copy TSV. Repeat with a paraphrased note. Learned examples persist in IndexedDB on the same browser/origin. Export JSON backups; inspect/remove or reset examples. No notes are sent to an inference API; third-party model/runtime asset downloads are required. The initial model is frozen; only the example bank changes.

## Limits
Extractive sorting only, not reliable automatic demographic separation, medical summarization or numeric/temporal/negation interpretation. Manually split and correct as required. Final census field edits do not train the classifier. Similarity votes are not clinical confidence. No service worker/full offline guarantee in this release. Runtime and weights may be cached by browser but cache may be evicted. No Google Sheets sync, accounts, shared learning, encryption, or patient matching. Never publish real notes or learned packs in the repository. Third-party code runs in the page; institutional security review and self-hosted pinned assets are required before clinical use. No phone/browser model runtime test performed during generation.

## Published URL
If your GitHub username is `jpchanmd`, the expected URL is `https://jpchanmd.github.io/RoundsAdaptive/` after Pages deployment. This is not a pre-published URL. Include `.nojekyll` when uploading. Never commit notes, exported knowledge packs, or patient data. This renamed version uses a new local database; import a reviewed knowledge export if migrating from the earlier prototype.
