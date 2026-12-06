# LT603: soupsieve and HTML dependency advisories

New advisories turned CI's `pip-audit` and `HTML dependencies` jobs red on
main's unchanged locks (green at a907ef0, 2026-11-06).

## Python

soupsieve2.9.2 (via beautifulsoup4) was affected by CVE-2026-126190,
CVE-2026-126191, CVE-2026-126192 and CVE-2026-126193; the highest fix version
is4.0.0. `pyproject.toml` now carries a direct `soupsieve>=4.0.0` floor and
the lock resolves soupsieve4.1.4. soupsieve4 requires Python3.11.5, so
`requires-python` rises from `>=3.11` to `>=3.11.5`; CI and the Docker image
run3.13. The lock also drops `tomli`, needed only below3.11. Remove the
direct floor once beautifulsoup4 itself requires soupsieve4.

## HTML tooling

`npm audit fix` in `src/project_remedy/html_tools` moves ws8.22.0→8.23.1
(3 advisories: 1 moderate, 2 high), glob14.0.4→14.0.7 and
minimatch11.0.5→11.0.10. package.json and the checker versions (axe-core4.12.0,
pa11y10.0.0, Lighthouse13.6.0) are unchanged.

## Verification and limits

Locally (Node22.23.4, Python3.13): `pip-audit` on the exported production lock
and `npm audit --omit=dev` report no vulnerabilities; engine-strict `npm ci`
and `tools/prove_html_dependency_runtime.mjs` pass; `pytest tests/unit` passes.

Both lock hashes changed, so `.github/stack-proof/lt212-inputs/inputs.json`
pins the new hashes, as LT227 did. As README says, a new lock requires new
matching assembled-package acceptance: the LT212 staged candidate's earlier
receipts do not transfer, and its package proof must be rerun before handoff
acceptance. This change does not deploy or accept anything.
