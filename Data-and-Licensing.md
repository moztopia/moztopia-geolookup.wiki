# Data coverage, licensing and roadmap

## Data availability

No national data packs are installed or bundled. The backend supports explicit dataset provisioning; that does not establish complete country coverage. Initial targets remain Thailand, Türkiye, United States, EU member countries and Australia.

## Target administrative examples

- Thailand: country → province → district → subdistrict → village (muban, including Moo number where available).
- Istanbul: country → province → district → neighbourhood (mahalle).

Other countries retain their own administrative terminology and regional variations. Postal codes are associated data rather than hierarchy levels. Roads, buildings, house numbers and units are outside the reference hierarchy.

## Coverage and provenance records

Names, postal associations and boundaries are audited separately. Sources, versions, retrieval evidence and licenses must remain traceable. Missing records are tracked for joint follow-up rather than fabricated.

- [Dataset initiative](https://github.com/moztopia/moztopia-geolookup/issues/1)
- [Thailand](https://github.com/moztopia/moztopia-geolookup/issues/2)
- [Türkiye](https://github.com/moztopia/moztopia-geolookup/issues/3)
- [United States](https://github.com/moztopia/moztopia-geolookup/issues/4)
- [European Union](https://github.com/moztopia/moztopia-geolookup/issues/5)
- [Australia](https://github.com/moztopia/moztopia-geolookup/issues/6)
- [Licensing and deployment clearance](https://github.com/moztopia/moztopia-geolookup/issues/7)

The [versioned fixture provenance record](https://github.com/moztopia/moztopia-geolookup/blob/0.3.0/tests/Fixtures/README.md) is the maintained source for test facts and attribution. All fixture polygons, the synthetic village, ZZ nodes and prefix examples are artificial. Populated-place points and statistical approximations do not establish official administrative boundaries. See [dataset provisioning](Installation#provision-a-local-dataset) for geometry and producer responsibilities.

## Licensing

PHP source uses [Apache-2.0](https://github.com/moztopia/moztopia-geolookup/blob/0.3.0/LICENSE). Preserve the exact [Moztopia NOTICE](https://github.com/moztopia/moztopia-geolookup/blob/0.3.0/NOTICE); that file is authoritative.

Third-party dataset licenses are independent of the source-code license. Research acquisition and a passing import are not legal deployment or redistribution clearance. License/source gaps remain tracked for later resolution with the owner.

## Roadmap

The broader [product initiative #10](https://github.com/moztopia/moztopia-geolookup/issues/10) remains open. The following commands/flows are planned and are not implemented:

- [Artisan SDK-generation wrapper #14](https://github.com/moztopia/moztopia-geolookup/issues/14): `php artisan moztopia:geolookup:api --generate=python`, with the three friendly client targets.
- [Country/optional-boundary installer #15](https://github.com/moztopia/moztopia-geolookup/issues/15): explicit interactive setup after Composer installation, with equivalent non-interactive options. Ordinary dependency installation is not a reliable wizard.

The repository remains private. Packagist publication, CI and deployment are not configured.

[Documentation home](Home)

by-dolly
