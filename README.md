# RoundsAdaptive v0.2
Developed by JChan. Experimental local clinical NLP, not clinically validated.

## Upgrade existing GitHub Pages repository
1. Export personal examples from v0.1 as a private backup.
2. Unzip release. Upload **contents** to the existing `RoundsAdaptive` repository root, replacing same-name files. Preserve `knowledge/` directory. Do not upload ZIP. Include hidden `.nojekyll`.
3. Commit to the existing Pages branch (typically main). Keep Settings > Pages > main / root unchanged.
4. Open https://jpchanmd.github.io/RoundsAdaptive/ and hard refresh. Studio: `/RoundsAdaptive/studio.html`.
5. Existing IndexedDB name, model version and personal storage key are unchanged. Same browser/origin should retain personal examples. Export a backup first.

## Workflow
Welcome, Quick help, Detailed guide and Math under the hood are available on startup and in header. Initialize encoder, load synthetic note, classify, correct/split labels, explicitly approve de-identified spans, Learn, build and verify census, copy TSV. Edits of final TSV are not learning examples. Model weights are frozen. No external inference calls; third-party runtime/model asset downloads are required. No full offline reopening guarantee.

## Collective learning
Residents choose Contribute, inspect and de-identify JSON, then voluntarily transfer through an institution-approved private channel. There is no automatic upload or account system. Studio imports multiple compatible packs, groups normalized exact text, exposes label conflicts, and offers a near-duplicate scan (first 500 groups, top 30 matches). Select labels and explicitly approve each candidate, certify review, export master and manifest. No automatic near-duplicate merging. Validate independently before release. Publish only synthetic or otherwise authorized non-sensitive examples. The supplied master-v0 is empty, not collected clinical data. Put exported master-vN.json and manifest.json in knowledge/; keep prior versions. Users choose Check collective update. Personal examples remain independent; rollback restores the immediately previous collective snapshot. Import personal packs merges, retaining existing labels on exact conflicts. Priority on identical normalized text: personal > collective > core. No arbitrary numerical layer weights.

## Validation
Initialize the encoder. Import independent held-out labeled examples in the same knowledge JSON schema; embeddings must come from the same encoder. Exact overlap is blocked, but near duplicates and patient-level overlap require manual screening. Compare core vs combined exact-label accuracy, abstentions, per-label precision/recall. This is a span-level classification test, not a clinical safety validation. Use a locked, separately maintained test dataset and assess omissions, negation, numerical/dose accuracy and workflow time separately. Never train on test examples. Studio is a local tool, not access-controlled even if hosted publicly.

## Limits and privacy
No secure contribution server, institutional authentication, clinical deployment approval, automatic longitudinal merging, fine-tuning, or automatic semantic redaction. Exported text and embeddings may be sensitive; no identifiable notes or user exports on public GitHub. Third-party scripts run in the page; institutional security review and pinned self-hosted assets are needed before clinical use. Use synthetic data first. Browser caching and persistence may be evicted. Runtime and mobile behavior not tested in this release.

## Test
`node test.mjs`; `node --check app.mjs`; `node --check studio.mjs`; `node --check help.mjs`. Local browser: `python3 -m http.server 8000`, open localhost:8000. No build step.
