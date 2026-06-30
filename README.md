# AGID Southern Africa Index

AGID Southern Africa index for Africa country and territory repository coordination.

## Status

- Owner: `dawnportinfo-design`
- Repository: `agid-africa-southern-africa-index`
- Stage: `wave-0-index`
- Index readiness: `index-ready`
- Country data readiness: `sample-ready`
- Privacy: no raw personal address, recipient, precise private coordinate, witness, proof-secret, or private-key material.

## Scope

The Southern Africa index tracks country packs with rural delivery, mining and port corridors, sparse-area routing, and official/open-data source boundaries.

This repository is an AGID coordination index. It stores repository pointers,
safe source policy, postal status, quality gates, conformance status, and
special-region display policy for Africa address infrastructure.

It does not store private delivery addresses, recipient records, precise private
coordinates, witness material, proof secrets, private keys, large GIS extracts,
map tiles, search indexes, routing networks, or carrier operational datasets.

## Related Repositories

- `agid-country-za` - South Africa (ZA)
- `agid-country-zw` - Zimbabwe (ZW)
- `agid-country-zm` - Zambia (ZM)
- `agid-country-bw` - Botswana (BW)
- `agid-country-na` - Namibia (NA)
- `agid-country-mz` - Mozambique (MZ)
- `agid-country-ls` - Lesotho (LS)
- `agid-country-sz` - Eswatini (SZ)
- `agid-country-sh` - Saint Helena (SH)
- `agid-country-ac` - Ascension Island (AC)
- `agid-country-ta` - Tristan da Cunha (TA)

## Data Boundary

GitHub may contain synthetic fixtures, rules, manifests, source notes, postal
status, repository placement, and quality gate metadata. Large geography,
hydrographic datasets, building polygons, OSM/Overture extracts, routing
networks, map tiles, search indexes, and generated caches must stay in external
content-addressed packs.

## Country And Territory Creation Policy

Physical country repositories are created only when they have enough content to
be useful: README, manifest, postal status, source policy, quality gates,
synthetic tests, no-raw-address guardrails, and a maintainer path. Planned child
repositories stay in this index until data volume, ownership, or pull-request
pressure justifies a split.

## Postal-Weak, Humanitarian, And Rural Policy

Many Africa country packs require AGID-first delivery, postal-equivalent zones,
informal settlement handling, rural and nomadic addressing, island and desert
delivery profiles, humanitarian delivery workflows, and city-growth tracking.
These modes must be declared as technical address infrastructure, not as raw
address publication.


## Special Region Policy

AGID repository placement is a technical address-data organization rule. It does
not imply sovereignty, recognition, or territorial ownership. Disputed, de
facto, overseas, island, desert, polar, maritime, or special regions must carry
explicit source, license, canonical region, and display policy before data
publication.

## Validation

The repository includes JSON manifests and a lightweight GitHub Actions workflow
that validates JSON files. Public release content must pass AGID no-raw-address
review before data publication.
