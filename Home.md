# GeoLookup

GeoLookup is the planned Laravel package `moztopia/geolookup` for local administrative address search, postal-code lookup and coordinate-to-location lookup. Applications provide their own interfaces; GeoLookup supplies the backend.

**Status: package foundation implemented at source version 0.1.0, 18 November 2026. HTTP endpoints, lookup services and SDK generation remain planned.** Country coverage is still under investigation.

## Administrative locations

Country-specific hierarchies can have different depths, including regional exceptions. A consumer can select any supported node, including an entire country, without selecting its deepest child.

- Thailand: country → province → district → subdistrict → village (muban, including Moo number where available).
- Istanbul: country → province → district → neighbourhood (mahalle).
- Other countries retain their own administrative types and terminology. Overlapping geographic relationships need explicit handling; strict nesting is not assumed universally.

Postal codes are associated data rather than administrative levels. Roads, buildings, house numbers and units are outside the reference hierarchy.

## Planned backend capabilities

- Progressive text search across place names, aliases, abbreviations and administrative context: for example `Thaiburi, Thailand` or `Bethel Acres, OK`.
- Postal-code search with exact matches ranked before partial matches. The precise partial-matching rule remains to be finalized.
- Place detail, children and ancestors, with stable opaque identifiers and structured JSON.
- Coordinate lookup using installed boundary polygons, reporting the depth actually resolved. Nearest-centre lookup must not be represented as administrative containment.
- A PHP API and included HTTP endpoints with a bundled `openapi.yaml`. Route prefix, middleware and authentication are host-application choices.
- SDK generation presets: `python`, `dart-dio` and `typescript-axios`.

Proposed command name: `php artisan moztopia:geolookup:api --generate=python`. This command is not implemented yet; generator runtime and version selection remain design work.

## Installation direction

Laravel is required. PHP minimum: 8.4.27. Laravel 12 and 13 are supported. Tested: Laravel 12.73.0/Testbench 10 with PHP 8.4.27 and 8.5.12; Laravel 13.43.0/Testbench 11 with PHP 8.4.27.

Selective country installation is agreed, with boundary data optional. An explicit interactive Artisan installer is proposed after Composer installation, with equivalent non-interactive options for automation. Ordinary dependency scripts do not provide a reliable Composer installation wizard.

## Data coverage and gaps

Initial requested coverage: Thailand, Türkiye, United States, EU member countries and Australia. This is a target, not a declaration of complete available data.

- [Dataset initiative](https://github.com/moztopia/moztopia-geolookup/issues/1)
- [Thailand](https://github.com/moztopia/moztopia-geolookup/issues/2)
- [Türkiye](https://github.com/moztopia/moztopia-geolookup/issues/3)
- [United States](https://github.com/moztopia/moztopia-geolookup/issues/4)
- [European Union](https://github.com/moztopia/moztopia-geolookup/issues/5)
- [Australia](https://github.com/moztopia/moztopia-geolookup/issues/6)
- [Licensing and attribution follow-up](https://github.com/moztopia/moztopia-geolookup/issues/7)

Research continues with available sources; absent data is tracked for joint follow-up. Names, postal relationships and polygons are audited separately. Sources, versions, retrieval evidence and licenses must remain traceable. Research acquisition is not legal deployment clearance.

## Project and source baseline

[GeoLookup Project](https://github.com/orgs/moztopia/projects/58) · [Repository](https://github.com/moztopia/moztopia-geolookup) · [Moztopia](https://moztopia.com)

Initial planning baseline: local parent initialization commit `f847fc4ab0ebb7a17c65c6ae9670a47868a6a720`; this was the empty repository baseline before the foundation. Initial documentation work: [issue #8](https://github.com/moztopia/moztopia-geolookup/issues/8).

## Implemented foundation: 0.1.0

[Source version 0.1.0](https://github.com/moztopia/moztopia-geolookup/tree/0.1.0) pins merge commit `d064710d43b0c0dee79d42801623a0069f3c22d9` from [PR #13](https://github.com/moztopia/moztopia-geolookup/pull/13). The package has Composer metadata, automatic provider discovery, host-overridable/publishable configuration, Pest/Testbench tests and an actual consumer-install smoke script. [Installation and development instructions](https://github.com/moztopia/moztopia-geolookup/blob/0.1.0/README.md) describe the working foundation.

A real Laravel 13 consumer passed Composer path installation/discovery, configuration publication and configuration caching. No runtime server, CI or Packagist publication is configured. HTTP is disabled by default and no dataset is automatically downloaded. The future SQLite path is configured but no storage adapter or import pipeline is implemented in 0.1.0.

PHP source uses Apache-2.0 with the owner-provided `NOTICE`; data licenses remain independent. The HTTP/OpenAPI implementation is tracked separately in [issue #12](https://github.com/moztopia/moztopia-geolookup/issues/12).

by-dolly