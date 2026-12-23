# Architecture

## Approved design
Reproduce the original eurovision.com design rather than inventing a new brand: near-black navy canvas, original soft magenta/blue atmosphere, white Eurovision wordmark, floating rounded navigation, original display typography, full-bleed photography, rounded editorial split panels, portrait news cards and original heart-shaped flag SVGs. Preserve source desktop/mobile classes and original stylesheet. Keep hover, dropdown, carousel and tab interactions close to the source.

## Implementation
Managed static React/Vite/TypeScript website. No backend, authentication, database, payment collection or copied tracking scripts. Import all accessible sitemap public pages in a finite bounded-concurrency script, sanitize their body fragments and store individually as local JSON. Preserve original CSS and static font/flag/branding assets locally. Public photographic images retain their source URLs unless cached locally. Do not inject remote JavaScript. A shared React archive renderer loads a route-specific fragment, applies the source body classes, and wires safe local interactions for navigation, carousel controls, accordions, tabs, filtering and pagination. A local metadata index powers search and content navigation. Track source links, failures and import counts in an import summary. Always use local paths for internal links; authentication and commerce remain external official links with clear notices. Include a small replica notice and search affordance without obscuring the original page design. Use noindex for this personal copy.

## Files
- scripts/import_archive.py: deterministic public archive importer and static asset collector.
- client/public/archive/: sanitized HTML JSON documents, index and import summary.
- client/public/static/: original locally cached styles, icons, fonts and heart flags.
- client/src/: archive renderer, interaction controller and supplementary styles.
- client/public/manus-routes.json: route manifest using dynamic route patterns where the archive exceeds 1000 concrete entries.

## History destinations
History by year and History by country are primary Explore links. Preserve the original Eurodex directory design and heart-shaped flags. Year-history uses eight original source-filtered decade fragments under `archive/decades/`, from 1956 through the present, with stable `history/?decade=` URLs. Country-history preserves the full source country directory and local search, with links into copied country histories and participant entries. The finite `scripts/import_history.py` supplement generates decade fragments and safely reapplies the original default decade selector after the main importer completes.

## Verification
TypeScript diagnostics, production build, archive completeness/link checks, persistent tests for routing and sanitization, and HTTP readiness checks. No initial implementation browser/Playwright QA; inspect original reference only. Save the finished version to canonical main; do not publish automatically.

Persisted Vitest tests cover original Explore navigation, local history links, winner switching and cleanup, whole-card country search with original heart flags, decade selection, route normalization, accent-insensitive search, invalid page payloads, and both raw-gzip and transport-decompressed archive responses. jsdom is a development-only dependency; no browser execution or production backend is required.
