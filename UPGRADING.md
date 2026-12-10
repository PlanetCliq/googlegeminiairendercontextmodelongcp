# Updating this reference

This repository is documentation-focused; it does not currently define a
software migration path. Use this guide when updating its model catalog,
pricing, limits, or policy material.

## Updating product information

1. Check the provider's current primary documentation and record the source
   URL and the date checked.
2. Confirm product name, model identifier, release stage, endpoint, region,
   limits, and retirement status independently; do not infer one from another.
3. For prices, state the currency, billing unit, region or market, and any
   assumptions. Treat exchange rates, taxes, and consumer plan details as
   time-sensitive and jurisdiction-specific.
4. Update all affected tables and explanatory text together. Preserve
   uncertainty when an official source is silent or ambiguous.
5. Review linked sources, Markdown rendering, and consistency with the
   [Changelog](CHANGELOG.md). Note meaningful changes in the changelog.

## Updating repository metadata or policies

When project identity, maintainers, license, or reporting procedures change,
update the related files consistently: `CITATION.cff`, `AUTHORS.md`,
`CONTRIBUTORS.md`, `CODEOWNERS`, `GOVERNANCE.md`, `MAINTAINERS.md`, `LICENSE`,
`COPYING.TXT`, `NOTICE`, and the applicable policy documents.

Do not silently replace the license for existing contributions. A license
change requires review of contributor rights and explicit maintainer approval.
Keep `LICENSE` and `COPYING.TXT` identical when the project license terms are
updated.

## No code migration guarantees

If software, scripts, or generated data are later added, document their
compatibility and migration steps here before publishing breaking changes.
