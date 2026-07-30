# ethauditor_testdata

Test data for eth auditor.

## Contents

- `eth_auditor_result/` — Contains one subdirectory per audit run, named
  `eth_audit_<date>_<hour>` or `eth_auditor_<date>_<hour>`, e.g.
  `eth_audit_2026-07-27_19`.

Each run directory typically includes:

- `audit_logs/` — per-iteration/per-client audit log JSON files (e.g.
  `audit_phase1_iter10_phase1_main_*.json`, `..._phase1_sub_<client>_*.json`).
- `iterations/` — per-client LSG (Local Spec Graph) snapshots for each
  iteration, e.g. `LSG_<client>_iter<N>.yaml`.
- `checkpoints/` — per-iteration checkpoint files, e.g.
  `checkpoint_phase1_iter<N>.json`.
- `LSG_<client>_final.yaml` — final LSG spec per client (e.g. grandine,
  lighthouse, lodestar, prysm, teku).
- `Global_LSG_Spec_Enriched.yaml` — the merged/enriched global LSG spec.
- `Audit_Diff_Report.{json,md,zh.md}` — diff report between clients
  (English/Chinese Markdown + JSON).
- `Audit_False_Positives.md` / `Audit_Unverified_Leads.md` — audit
  findings triage notes.
