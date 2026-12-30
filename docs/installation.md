# Installation and runtime prerequisites

## Current scope

The four GeoNode patterns are design-stage and this repository has no Compose file or clean-checkout deployment command. The fleet description is historical context, not an installation procedure. Do not use a fleet host or production database to validate this cookbook.

## Required components

A full GeoNode environment typically includes the GeoNode application stack, PostgreSQL/PostGIS, GeoServer for publishing, and supporting services defined by the selected GeoNode release's deployment profile. Exact service names, image versions, environment variables, volumes, and resource requirements must come from the matching official release—not from assumptions or a different release's Compose file.

- Docker Engine and Docker Compose plugin for the documented containerized approach.
- A GeoNode release and its matching official deployment configuration.
- PostgreSQL/PostGIS versions supported by that GeoNode release.
- GeoServer version supported by the same release profile.
- Persistent storage sized for uploaded documents, geospatial data, and database volumes.
- A local-only test hostname/ports and synthetic data for validation.

Use the official [GeoNode installation documentation](https://docs.geonode.org/) and select one release consistently across the application, Compose files, GeoServer, and database images.

## Provisioning workflow (not yet automated here)

1. Select and record an exact GeoNode release and its supported dependency matrix.
2. Obtain the matching official deployment/Compose bundle; this cookbook currently does not include one.
3. Review all images, exposed ports, environment variables, default credentials, volumes, and startup dependencies before execution.
4. Replace all example credentials with local disposable secrets; never commit them.
5. Bind development services to loopback or an isolated private network. Do not publish admin endpoints.
6. Start only a disposable local stack following the selected release's official guide.
7. Verify application health, database readiness, GeoServer connectivity, and a synthetic layer publication/read-back.
8. Record exact image digests, commands, ports, volumes, and teardown steps before this cookbook claims reproducibility.

**Status: software components and upstream installation source identified; no local deployment command or runtime validation is claimed.**
