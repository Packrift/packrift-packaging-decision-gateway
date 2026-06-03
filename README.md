# Packrift Packaging Decision Agent Gateway Source Corpus

This repository is the public source-of-record corpus for the Packrift Packaging Decision Agent Gateway.

- Canonical gateway: https://packrift-packaging-decision-gateway.vercel.app/
- Source atlas: https://packrift-packaging-decision-atlas.vercel.app/
- Generated at: 2026-06-03T05:30:45Z

## Public Corpus Rollup

- 4,854 upstream public SKUs represented from the Packrift catalog snapshot
- 4,935 represented source atlas URLs
- 8 decision families
- 24 product types
- 6 price bands
- 3 inventory bands
- 6 size bands
- 5 weight bands
- 58 gateway sitemap URLs
- 40 public sample packaging-decision rows

## Included Files

The repository includes the static gateway pages, public JSON/JSON-LD metadata, API description files, LLM discovery files, sitemap, robots file, citation metadata, and the public sample data used by the gateway.

The checksum manifest covers the tracked public corpus files and excludes the checksum file itself.

## Boundaries

The public sample rows use price bands, inventory bands, size bands, and weight bands. They do not include exact source prices, exact inventory counts, exact dimensions, or exact weights.

The bands are catalog snapshot summaries, not checkout commitments, live delivery promises, packaging guarantees, or rich-result claims.

This source corpus does not include supplier cost, private margin, customer identifiers, cart identifiers, order identifiers, payment identifiers, freight quote data, private feed data, credentials, private local source paths, live checkout data, or any non-public search-console data.
