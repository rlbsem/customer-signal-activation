# Console Visual Redesign — Presentation Evidence

This directory stores freshly rendered before-and-after screenshots and verification provenance for the **Commercial Signal Prioritization Workbench** visual modernization across `web/index.html` (consent signal capture bench), `web/seller.html` (governed seller workbench), and `web/lifecycle.html` (lifecycle operations & experiment console).

## Separation From Historical Acceptance Evidence

All historical acceptance artifacts, baseline manifests, and screenshots remain **preserved byte-for-byte** under:
- `docs/images/**`
- `docs/evidence/seller/**`
- `docs/evidence/lifecycle/**`
- `docs/evidence/lifecycle-experiment/**`
- `docs/evidence/connected-integration/**`

Files in `docs/evidence/console-redesign/` are additive presentation previews captured from the live local FastAPI / SQLite interfaces against identical deterministic fixture data.

## Preview Inventory

- `before-intake-1440.png` / `after-intake-1440.png`: Consent signal capture bench (`web/index.html`) after analytics consent and 3 events (`page_view`, `pricing_view`, `generate_lead`).
- `before-seller-1440.png` / `after-seller-1440.png`: Seller workbench (`web/seller.html`) showing recorded inference, governed review, approved CRM task, and persisted receipt.
- `before-lifecycle-1440.png` / `after-lifecycle-1440.png`: Lifecycle operations (`web/lifecycle.html`) after exact approval, lost acknowledgment, and independent receipt reconciliation.
- `before-experiment-1440.png` / `after-experiment-1440.png`: Lifecycle Experiment & Outcomes tab (`web/lifecycle.html`) showing synthetic randomized trial population, arm comparison, and assignment ledger.
- `after-mobile-seller-390.png` / `after-mobile-lifecycle-390.png` / `after-mobile-lifecycle-320.png`: Responsive mobile verification with zero horizontal overflow.
