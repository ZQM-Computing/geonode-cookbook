# GeoNode Cookbook

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Computing — Geospatial Engineering & Scientific Computing</strong><br>
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)


## Purpose and scope

A **GeoNode cookbook** — catalog, maps, and documents on Django and GeoServer. Fleet evidence is Node-1 only: the Compose stack there is verified serving via its SITEURL host (nginx 8083 → HTTPS 443), while Node-3 GeoNode is NOT installed (Docker resume pending). Patterns are drawn from the Node-1 deployment (as of Oct 2026; verify against the current fleet). It is intended for Platform engineers who run a full geospatial catalog and map portal. Validate each pattern against your own data, software versions, and operating environment before adopting it.

Platform engineers who run a full geospatial catalog and map portal.

## Status

**Status:** Active, public — first pattern pass written (design-only, gate 1 target; runtime validation pending).

**What this repository is:** GeoNode patterns — see the table below.

**What it contributes:** Part of the ZQM Computing geospatial portfolio. The umbrella index for the series is [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks).

**Standing:** This repository is maintained independently. Automated checks cover only the paths and environments configured in its workflows; they do not establish production readiness or operational certification.

## Installation

See [docs/installation.md](docs/installation.md) for software setup, platform prerequisites, and verification boundaries.

## Prerequisites

- GeoNode via Docker Compose
- PostGIS-backed Postgres
- GeoServer for the publishing pass (see geoserver-cookbook)

## Quickstart

No clean-checkout quickstart is documented. The first pattern pass is design-only and runtime validation remains pending.

## Examples / Patterns

### Patterns

| # | Example | Status | What it demonstrates |
|---|---------|--------|----------------------|
| 01 | [01-compose-deploy](examples/01-compose-deploy/README.md) | Written | Deploying GeoNode with Compose and its service map |
| 02 | [02-layers](examples/02-layers/README.md) | Written | Publishing layers and setting permissions |
| 03 | [03-maps-documents](examples/03-maps-documents/README.md) | Written | Composing maps and attaching documents |
| 04 | [04-geoserver-pairing](examples/04-geoserver-pairing/README.md) | Written | How GeoNode drives GeoServer publishing |
### Repository layout

```text
geonode-cookbook/
├── examples/01-compose-deploy/
├── examples/02-layers/
├── examples/03-maps-documents/
├── examples/04-geoserver-pairing/
├── README.md
└── LICENSE
```

## Validation

The README does not provide a local validation command or a runtime-validation record. Preserve the pattern status shown above; do not infer runtime validation from the presence of design documentation.

## Coordinate reference systems and spatial semantics

This README does not establish one repository-wide CRS/SRID, axis order, or unit convention. Each spatial example must document its input/output CRS, units, axis order, and transformation behavior before use.

## Data provenance and licensing

The README describes patterns drawn from a Node-1 deployment snapshot as of October 2026. It does not identify a redistributable dataset or grant data rights. Verify current fleet state and source-specific terms before reuse.

## Performance and operational limits

No representative performance benchmark, capacity guarantee, or production workload limit is established by this README. Validate memory, storage, network, and dataset-scale requirements in the target environment.

## Security

Do not commit credentials, private datasets, tokens, or sensitive operational configuration. Review authentication, network exposure, and least-privilege settings before using any live-tool or service-backed pattern. This README does not certify production security.

## Relationships

- [geoserver-cookbook](https://github.com/ZQM-Computing/geoserver-cookbook) — Publishing, styling, federation, and securing OGC services
- [geonetwork-cookbook](https://github.com/ZQM-Computing/geonetwork-cookbook) — Spatial metadata catalogs, harvesting, and CSW search
- [postgis-cookbook](https://github.com/ZQM-Computing/postgis-cookbook) — Spatial indexing, joins & KNN, SRID management, vector tiles

Related cookbook links are documentation references unless a specific pattern documents and validates a build dependency, runtime dependency, data flow, or deployment relationship.

## Maintenance

- First pattern pass: the first two table rows
- Second pass: the remaining rows, from fleet-verified setups

Maintained independently by ZQM Computing. Fleet and version statements are dated observations; verify current versions and runtime state before adopting a pattern.

## Contributing

A contributing guide lands with the first pattern pass. Report security issues to <zqmcomputing@gmail.com> — please do not open a public issue for those.

## License

MIT — see [LICENSE](LICENSE).
