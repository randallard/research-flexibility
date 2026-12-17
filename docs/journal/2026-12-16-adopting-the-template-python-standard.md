# 2026-12-16: Adopting the template's Python standard

This repo came from research-kit, so it carried research-kit's own Python rules (ADR-0002, ADR-0003).
The template has since made them inherited standards, ADRs 1026 to 1035 (template `168c1aa`). This
change adopts them, the same way research-kit does in its journal `2026-12-16-2`. The code and config
here were identical to research-kit's before the change.

- **ADRs:** 1026–1035 copied in. 0022 says the inherited standard replaces this repo's own, and 0002
  and 0003 are superseded. 0023 says yes to the `Any` registry, to be switched on in a follow-up change
  (Ryan: *"Yes, but later"*). 0024: no Rust core.
- **Config:** Python 3.14 → 3.15; `required-version`; `no-build`; the two basedpyright settings;
  pip-audit; the `python supply chain` CI job; the template's `project-conventions` and `renovate.json`.
- **Checked locally on 3.15.2:** ruff, format, basedpyright (0 errors), pytest (62 passed, 3 skipped:
  the `init-topic` tests skip in a topic repo), pip-audit, docs hygiene, `research-kit check`,
  `zensical build --strict` and `export`. Lychee, axe and the online DOI check run in CI.

The research itself is untouched. The ledger (`docs/PROGRESS.md`) still waits at Define.
