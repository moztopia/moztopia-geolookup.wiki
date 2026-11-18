# GeoLookup

GeoLookup is the Laravel package `moztopia/geolookup` for local administrative location search, postal lookup and coordinate containment. Applications supply their own interfaces; GeoLookup supplies the backend.

**Implemented source version: [0.2.0](https://github.com/moztopia/moztopia-geolookup/tree/0.2.0), 18 November 2026.** The PHP service, opt-in HTTP interface, SQLite provisioning and OpenAPI contract are working. No national data packs are bundled. Country completeness remains under investigation.

## Administrative locations

Hierarchies use country-specific administrative types and can vary by region. Every supported node is a valid final selection, including a country or a subdistrict that has children.

- Thailand target: country → province → district → subdistrict → village (muban, including Moo number where available).
- Istanbul target: country → province → district → neighbourhood (mahalle).
- Other countries retain their own terminology and depth. Additional geographic relationships are metadata independent of the display parent; they do not add search scopes or ancestors.

Postal codes are associated strings, preserving leading zeros, rather than administrative levels. Roads, buildings, house numbers and units are outside this reference hierarchy. These examples describe the model and intended coverage, not installed national datasets.

## Working backend

- Progressive name, alias and ancestor-context search accepts `Thaiburi, Thailand` and `Bethel Acres, OK` against the documented fixtures. Country abbreviations and transliterations belong in imported aliases.
- Partial text matches use indexed token prefixes; postal matching ignores separators and uses directly associated code prefixes. Exact postal codes rank before postal prefixes, then exact names, then other contextual matches. There is no fuzzy typo-correction guarantee.
- Place detail, direct children and country-to-parent ancestors use stable package-owned UUIDv4/v7 identifiers. Source identifiers remain separate. Search and children have deterministic bounded pagination.
- Coordinate lookup uses installed Polygon/MultiPolygon boundaries, including holes and antimeridian rings. It returns ambiguous branches and reports the actual matched/requested types. An unavailable requested depth returns the deepest match with `complete=false`; no polygon match returns an empty list.
- Boundary containment does not use nearest-place estimation. The producer must establish provenance, topology, completeness and rights. Planar GeoJSON containment is not a surveying guarantee or evidence of official administrative authority.

The shared PHP API is resolved with `app(Moztopia\GeoLookup\GeoLookup::class)`. See the [versioned PHP examples and dataset provisioning guide](https://github.com/moztopia/moztopia-geolookup/blob/0.2.0/README.md).

## Included HTTP interface

Publish configuration with `php artisan vendor:publish --tag=geolookup-config`, then enable `http.enabled`. The default prefix is `api/geolookup/v1`; prefix and middleware are configurable. The host owns authentication, authorization, CORS and throttling. HTTP is disabled by default.

```http
GET /api/geolookup/v1/search?q=Thaiburi%2C%20Thailand
GET /api/geolookup/v1/search?q=80160&country=TH
GET /api/geolookup/v1/places/{id}
GET /api/geolookup/v1/places/{id}/children
GET /api/geolookup/v1/places/{id}/ancestors
GET /api/geolookup/v1/reverse?latitude=8.66239&longitude=99.87876&stop_at=subdistrict
GET /api/geolookup/v1/openapi.yaml
```

Lookup requests require a compatible installed dataset. The coordinate example requires genuine installed polygons for a real administrative result. The served contract works without a dataset and reflects the configured prefix. Package errors use JSON with 422 for invalid input, 404 for an unknown place and 503 for unavailable/incompatible data. Host middleware controls its own errors.

[OpenAPI 3.0.4 contract](https://github.com/moztopia/moztopia-geolookup/blob/0.2.0/openapi.yaml) · [Client presets and commands](https://github.com/moztopia/moztopia-geolookup/blob/0.2.0/sdk/README.md)

Python, Dart Dio and TypeScript Axios presets were tested with OpenAPI Generator 7.27.0. Python/Dart generated models parsed actual PHP JSON; TypeScript compiled both module targets. Dart built with no analysis errors and four generated unused-code warnings. The Artisan SDK command is still [issue #14](https://github.com/moztopia/moztopia-geolookup/issues/14); generated clients are not published packages.

## Installation and validation

Laravel 12 or 13 is required. Supported PHP branches are 8.4.27+ within 8.4 and 8.5.12+ within 8.5. Queries/provisioning need PDO SQLite with FTS5. Provider discovery does not need installed data or SQLite. Composer installation performs no dataset downloads or interactive setup.

Use the [installation instructions](https://github.com/moztopia/moztopia-geolookup/blob/0.2.0/README.md) for a Composer path repository until publication. Provision a new dataset explicitly; runtime connections are read-only and existing files are never overwritten. Build an updated file separately, switch host configuration and restart long-lived workers. Selective country/optional-boundary installation is tracked in [issue #15](https://github.com/moztopia/moztopia-geolookup/issues/15).

Validation covered Laravel 12.73.0/Testbench 10 and Laravel 13.43.0/Testbench 11 with PHP 8.4.27 and 8.5.12: 43 tests/135 assertions in each combination, Composer validation and Pint. A real Laravel 13 consumer passed HTTP-kernel checks before and after configuration/route caching. No HTTP server, CI, Packagist publication or deployment is configured. Synthetic fixtures test behavior, not country coverage.

## Data coverage and licensing

Initial targets remain Thailand, Türkiye, United States, EU member countries and Australia. Names, postal associations and boundaries are audited separately. Sources, versions, retrieval evidence and licenses must be traceable. All test polygons, the synthetic village and ZZ nodes are explicitly artificial; populated-place points and statistical approximations are never official administrative boundaries.

- [Dataset initiative](https://github.com/moztopia/moztopia-geolookup/issues/1)
- [Thailand](https://github.com/moztopia/moztopia-geolookup/issues/2)
- [Türkiye](https://github.com/moztopia/moztopia-geolookup/issues/3)
- [United States](https://github.com/moztopia/moztopia-geolookup/issues/4)
- [European Union](https://github.com/moztopia/moztopia-geolookup/issues/5)
- [Australia](https://github.com/moztopia/moztopia-geolookup/issues/6)
- [Dataset licensing and deployment clearance](https://github.com/moztopia/moztopia-geolookup/issues/7)

PHP source uses Apache-2.0 and preserves this exact [NOTICE](https://github.com/moztopia/moztopia-geolookup/blob/0.2.0/NOTICE):

```text
GeoLookup
Copyright 2026 Moztopia
https://moztopia.com

Originally developed by Moztopia.
```

Third-party dataset licenses are independent. Research acquisition is not legal deployment clearance.

## Source and project records

[GeoLookup Project](https://github.com/orgs/moztopia/projects/58) · [Repository](https://github.com/moztopia/moztopia-geolookup) · [Moztopia](https://moztopia.com)

This guide describes source merge `71b1bf7d125fe30936eba26a1f3d2973f73d16fb`, immutable tag `0.2.0`, from [PR #16](https://github.com/moztopia/moztopia-geolookup/pull/16) / [issue #12](https://github.com/moztopia/moztopia-geolookup/issues/12). The original package foundation is [0.1.0](https://github.com/moztopia/moztopia-geolookup/tree/0.1.0), merge `d064710d43b0c0dee79d42801623a0069f3c22d9`, [PR #13](https://github.com/moztopia/moztopia-geolookup/pull/13). The broader [product initiative #10](https://github.com/moztopia/moztopia-geolookup/issues/10) remains open for the installer and SDK command.

by-dolly
