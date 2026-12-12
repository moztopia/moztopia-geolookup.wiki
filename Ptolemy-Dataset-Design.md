# GeoLookup 1.0 Ptolemy dataset design

**Status — proposal for review.** The published baseline is GeoLookup `0.9.0` Leif, source commit `a379ff39a2e0215e8d51257498af20d7f238c74b`. Command names, pack names, manifests, output, and deployments below describe the proposed 1.0 design. The examples use illustrative packages, versions, and data. [Published baseline](https://github.com/moztopia/moztopia-geolookup/releases/tag/0.9.0) · [Current installation guide](Installation)

## Decisions and scope

| Decision | Design implication |
| --- | --- |
| Publish GeoLookup as a Laravel Composer package | The package contains the lookup engine, pack validation, and the sync command. Apps choose their own coverage. |
| Distribute independently versioned data packs | An app can add Thailand, then add Malaysia or Laos, or update one dataset while keeping its other pack versions pinned. |
| Use Composer for selection and `php artisan moztopia:geolookup:sync` for activation | Add or remove a dependency to change coverage. Sync reconciles the installed dependencies with the local lookup database. |
| Normalize source data before publication | Maintain a mapping per upstream schema and publish one GeoLookup pack format. The consuming app runs the same sync for every pack. |
| Prioritize the EU, U.S., Southeast Asia, and Australia | Track source readiness and actual coverage country by country. Prove the shared workflow with a small release set and add packs independently. |

The implementation proposed here adds scoped regional packs, safe replacement of the local database, and pack provenance. The existing PHP and HTTP lookup APIs remain the application entry points. Host applications own HTTP routing choices, middleware, authentication, CORS, and deployment. Coverage is administrative names and hierarchy, with postal associations and boundary containment available when the pack includes suitable source data. [PHP API](PHP-API) · [HTTP API](HTTP-API)

## How data reaches an application

```text
Versioned upstream source
  -> source mapping and importer
  -> normalized records and source references
  -> validation and GeoLookup SQLite pack build
  -> immutable pack archive and Composer catalog entry
  -> app installs its chosen pack versions
  -> Artisan sync validates and assembles one local SQLite database
  -> PHP and HTTP lookups read that database
```

The publisher runs upstream acquisition, schema conversion, coverage checks, and packing. Composer resolves the dependency selection and installs the archives. Sync reads installed package files locally, assembles a validated database, and activates it in the app. Lookup remains local and read-only. Composer installs and application boots leave dataset activation to the explicit Artisan command, which can run without access to the upstream sites or pack catalog. [Current service provider](https://github.com/moztopia/moztopia-geolookup/blob/0.9.0/src/GeoLookupServiceProvider.php) · [Composer package archives](https://getcomposer.org/doc/05-repositories.md#artifact)

## Selecting and distributing packs

### Country and regional coverage

Use ISO alpha-2 country codes in the pack manifest. An optional subdivision selector identifies regional coverage. The Composer package name uses the lower-case scope, and the lookup record still carries the two-letter country code.

| Example | Scope | Expected contents |
| --- | --- | --- |
| `moztopia/geolookup-data-th` | `TH` | Thailand root and the administrative places and capabilities listed in the pack manifest. |
| `moztopia/geolookup-data-my` | `MY` | Malaysia root and declared coverage. |
| `moztopia/geolookup-data-us` | `US` | U.S. national coverage at the levels listed in the manifest. |
| `moztopia/geolookup-data-us-ok` | `US-OK` | U.S. and Oklahoma ancestors, plus the declared Oklahoma records. |
| `moztopia/geolookup-data-au-wa` | `AU-WA` | Australia and Western Australia ancestors, plus the declared Western Australia records. |

Treat the regional names as examples of the format. Measure representative U.S. and Australian artifacts before choosing which regions to publish separately. If the U.S. is split into regional packages, an optional `moztopia/geolookup-data-us-all` Composer metapackage can depend on the same regional packs. Adding nationwide coverage then keeps the regional place UUIDs. The bundle's dependency and version policy should be decided when there are actual shards to bundle. [Composer metapackages](https://getcomposer.org/doc/04-schema.md#type)

An EU app selects member-country packs, for example `FR` and `DE`. The EU and Southeast Asia are coverage priorities for the publisher. An individual app installs the country packs it needs. Two subdivisions in one country can coexist. Shared ancestor UUIDs are imported once and their records must agree. Overlapping whole-country and regional snapshots for the same country are rejected in 1.0. To switch between these scopes, update the app's Composer selection in one deployment and run sync after the intended set has been installed.

### Composer distribution

Use ordinary Composer libraries for data packs. Each contains files and a dependency constraint for compatible GeoLookup releases. Discover concrete installed pack packages through Composer's `InstalledVersions` API using the publisher's package name convention and a manifest at the package root. Validate that the package name, installed version, manifest scope, and pack version agree. A pack found through a bundle is treated the same as a direct dependency. A bundle has no data files and is excluded as an input. A missing path or manifest for a package advertised as a concrete pack fails sync with a diagnostic. Declare the Composer runtime API requirement in the engine when implementing discovery. [Composer runtime API](https://getcomposer.org/doc/07-runtime.md) · [Composer dependency and type schema](https://getcomposer.org/doc/04-schema.md)

The recommended production distribution is the main package through Composer and a Composer repository that points to immutable data-pack ZIPs. This lets hosted pack downloads and Composer use the same release bytes. If the packs use a dedicated Composer repository, the consuming app declares it in its root `composer.json`. Use a local Composer artifact repository to prove archive installation before choosing a public host. The catalog hostname and production Packagist publication are release decisions. [Composer repositories and dist archives](https://getcomposer.org/doc/05-repositories.md) · [Root repository configuration](https://getcomposer.org/doc/04-schema.md#repositories-root-only)

An illustrative `composer.json` inside a pack archive looks like this. The `version` is supplied by the package registry or generated for a local artifact. The engine compatibility range should reflect the package and schema combinations actually verified for the released pack.

```json
{
  "name": "moztopia/geolookup-data-us-ok",
  "description": "GeoLookup administrative data for Oklahoma",
  "type": "library",
  "version": "1.2.0",
  "require": {
    "moztopia/geolookup": "^1.0"
  }
}
```

### Version and artifact contract

| Version | What it identifies | Example |
| --- | --- | --- |
| GeoLookup package version | Application-facing engine and CLI behavior | `1.0.0` Ptolemy |
| Dataset version | One immutable release for a named pack | `moztopia/geolookup-data-us-ok` `1.2.0` |
| Manifest version | The metadata contract the sync reader understands | `1` |
| SQLite schema version | The layout and invariants readers and pack builders support | `1` for the current lookup schema |
| Upstream release and mapping revision | Which source bytes and conversion logic produced the pack | A source release date and a versioned mapping commit |

Publish an immutable archive per pack version. A name correction, geometry revision, coverage expansion, or normalized data change receives a new pack version. The engine version advances on the engine's own release schedule. Keep the archive checksum and catalog entry tied to the same release artifact. A checksum catches corruption or mismatches. Trust in the publisher and authenticated transport is needed to establish the archive's origin.

### Pack contents and manifest example

```text
composer.json
geolookup-pack.json
data.sqlite
ATTRIBUTION.md
```

The SQLite file contains normalized places, relationships, aliases, postal associations where available, and optional boundaries. A pack database includes the ancestors required for its own hierarchy and may be inspected independently. The installer rebuilds the combined app database and its search indexes so they reflect the installed selection and the current engine's normalization. It reads documented fields from data packs and builds the final schema itself.

The scope includes the UUID of the country root for a country pack or the named subdivision for a regional pack. Every place must be within that scope or on its required ancestor chain. Every in-pack relationship and boundary must reference a place in the pack. Identical shared ancestors can appear in multiple regional packs. A pack must pass validation on its own before publication.

This manifest uses synthetic Oklahoma records and placeholder digests to illustrate the contract. Real manifests record exact source evidence and applicable terms for each component.

```json
{
  "manifest_version": 1,
  "package": "moztopia/geolookup-data-us-ok",
  "dataset_version": "1.2.0",
  "sqlite_schema_version": 1,
  "scope": {
    "country_code": "US",
    "subdivision_code": "US-OK",
    "place_id": "00000000-0000-4000-8000-000000000071"
  },
  "coverage": {
    "place_types": ["country", "state", "county", "city"],
    "aliases": true,
    "postal_associations": false,
    "boundary_types": [],
    "notes": "Synthetic fixture for the regional-installation example."
  },
  "files": {
    "data.sqlite": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
    "ATTRIBUTION.md": "fedcba9876543210fedcba9876543210fedcba9876543210fedcba9876543210"
  },
  "sources": [
    {
      "id": "synthetic-ok-fixture",
      "publisher": "Moztopia",
      "release": "example-1",
      "url": "https://example.invalid/geolookup/oklahoma-fixture",
      "retrieved_on": "2026-12-12",
      "sha256": "afa0afa0afa0afa0afa0afa0afa0afa0afa0afa0afa0afa0afa0afa0afa0afa0",
      "components": ["hierarchy", "names", "aliases"],
      "terms_ref": "ATTRIBUTION.md",
      "attribution_file": "ATTRIBUTION.md"
    }
  ],
  "build": {
    "importer_revision": "example-importer-1",
    "mapping_revision": "example-mapping-1"
  }
}
```

Use actual source URLs or catalog identifiers, original file digests, and source-specific license identifiers or terms in production. Attribute each constituent source, including names, postal data, and polygons acquired separately. Record declared geographic scope, the administrative types actually present, and known gaps. A Boolean such as `postal_associations` indicates that the pack includes that capability somewhere within its stated coverage. Individual places can still lack a postal association.

## Normalizing publisher data

### One mapping per upstream schema

Keep one versioned mapping JSON per input schema. Reuse it across countries that use the same schema, such as an applicable Eurostat LAU table. Use a different mapping when the layout actually changes. A new edition of the same layout can reuse the mapping while the build records the exact input version and digest. JSON handles declarative details such as encoding, delimiters, source columns, assigned types, and required fields. Importer code handles transformations that require logic, including deriving an ancestor from a compound identifier, reconciling administrative mergers, and handling overlapping jurisdictions.

This is an example mapping for a simplified Thai input. The column names illustrate the mapping contract. Pin the actual DOPA layout, character encoding, and release when writing the production importer. A test fixture can use `01` and `0101` to ensure leading zeros survive.

```json
{
  "mapping_version": 1,
  "source_schema": "thai-register-example",
  "input": {
    "format": "delimited-text",
    "delimiter": "|",
    "encoding": "UTF-8"
  },
  "columns": {
    "source_id": "district_code",
    "parent_source_id": "province_code",
    "name": "district_name_th",
    "alias": "district_name_en"
  },
  "required_fields": ["source_id", "parent_source_id", "name"],
  "defaults": {
    "country_code": "TH",
    "type": "district",
    "local_type": "amphoe"
  }
}
```

For example, `01|0101|ชื่อทดสอบ|Fixture District`, under the fixture headers `province_code|district_code|district_name_th|district_name_en`, becomes the record below. The importer resolves the fixture province code `01` through the identity registry. These identifiers are synthetic.

```json
{
  "id": "00000000-0000-4000-8000-000000000124",
  "parent_id": "00000000-0000-4000-8000-000000000123",
  "country_code": "TH",
  "type": "district",
  "local_type": "amphoe",
  "name": "ชื่อทดสอบ",
  "aliases": ["Fixture District"],
  "postal_codes": [],
  "source": {
    "record_set": "thai-register-example",
    "id": "0101"
  }
}
```

An input with a missing required column, an unknown parent, or an unexpected change in the code layout should fail the build and identify the input and offending row or column. Keep an explicit diagnostics report for any exclusions approved by the publisher.

### Identity and relationships

- Keep an owned UUIDv4 or UUIDv7 for each place. Assign it once and look it up during subsequent builds from an import identity registry keyed by the source authority, identifier scheme, and external code. Preserve native source codes as strings and record them in provenance. Review source-code reuse or changes against the prior edition so a reused code cannot silently inherit a retired place's UUID.
- Preserve UUIDs across renames, source spelling changes, legitimate moves, geographic pack boundaries, and new translations where the entity itself continues. Record merges, splits, retirements, and code changes explicitly. A retired place can stop resolving. Any replacement mapping must come from evidence and its own documented contract.
- Keep one display parent for the main hierarchy, with a complete path to the country root. Use `local_type` for terms such as `amphoe`, `tambon`, or `barangay`. Keep the country-specific depth. For a U.S. city spanning county lines, use the applicable display parent and additional geographic relationships for verified county membership. Keep search scoping tied to the primary hierarchy unless a future API change explicitly expands it.
- Preserve original-script names and published alternate names. Carry aliases separately from source IDs. Keep postal codes as strings and model them as associations, including cases where several places share a code. Add boundaries only where source lineage, coverage, validity, and permitted use are established. [Current dataset builder](https://github.com/moztopia/moztopia-geolookup/blob/0.9.0/src/Data/SqliteDataset.php) · [U.S. Census place definitions](https://www.census.gov/programs-surveys/geography/about/glossary.html)

### Initial source research

| Priority | Candidate sources and how to use them | What still needs verification |
| --- | --- | --- |
| EU | Eurostat LAU correspondence tables provide a shared starting point for municipality codes. France offers commune queries by department. [Eurostat LAU](https://ec.europa.eu/eurostat/web/nuts/local-administrative-units) · [France administrative API](https://geo.api.gouv.fr/decoupage-administratif/communes) | Verify the local hierarchy for every country. NUTS is a statistical classification. Use jurisdictional evidence to identify administrative parents and applicable sources for legal boundaries. |
| U.S. | Census Gazetteer files expose IDs and state-specific selections. TIGER/Line distinguishes incorporated places from statistical places. [Gazetteer layout](https://www.census.gov/programs-surveys/geography/technical-documentation/records-layout/gaz-record-layouts.2026.html) · [TIGER/Line](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.html) | Verify counties, incorporated places, cross-county relationships, and which units qualify as administrative. Check postal associations on their own evidence. Size the nationwide data alongside an Oklahoma subset. |
| Southeast Asia | Start with Thailand DOPA, Malaysia MyGeoportal, and the Lao Statistics Bureau. The Philippines PSA is another candidate with a province-filtered code API. [Thailand DOPA](https://stat.bora.dopa.go.th/new_stat/webPage/statByYear.php) · [Malaysia MyGeoportal](https://www.mygeoportal.gov.my/en/unique-parcel-identifier-upi) · [Lao Statistics Bureau](https://www.lsb.gov.la/?lang=en) · [Philippines PSA](https://psa.gov.ph/classifications-api/access-guide) | Confirm usable depth, current definitions, and redistribution terms by source. A Lao province-scoped code export is still unverified. Keep native names and transliterations traceable. |
| Australia | ABS provides LGA codes and a filterable service. A Western Australia query returned only Western Australia features. [ABS geospatial services](https://www.abs.gov.au/statistics/standards/australian-statistical-geography-standard-asgs/edition-4-july-2026-june-2031/access-and-downloads/geospatial-web-services) · [ABS LGA definitions](https://www.abs.gov.au/statistics/standards/australian-statistical-geography-standard-asgs/edition-4-july-2026-june-2031/non-abs-structures/local-government-areas) | ABS explains that its LGA shapes approximate gazetted boundaries. Use the code and name data with accurate provenance. Verify state or territory boundary sources if publishing official containment coverage. |

Archive acquisition evidence and derived build reports separately from the package source. Keep raw acquired inputs out of the code repository. Compare each build with the previous one, including record counts, parent coverage, UUID continuity, exclusions, administrative changes, and changed geographic area or topology. Review material losses explicitly. Retain source terms, notices, and attribution with the resulting pack. Keep code licensing and dataset redistribution decisions in their respective records. [Existing data and licensing guide](Data-and-Licensing) · [Dataset initiative](https://github.com/moztopia/moztopia-geolookup/issues/1) · [Redistribution tracking](https://github.com/moztopia/moztopia-geolookup/issues/7)

## Sync contract and recovery

`php artisan moztopia:geolookup:sync` is the sole activation command. Its input is the set of concrete GeoLookup data packages installed for that application, including their installed versions. Running `composer require`, `composer remove`, or `composer install` changes what is available. Running sync applies that selection to the database.

### Step-by-step behavior

1. Resolve the existing `geolookup.database` path and check the app's SQLite and FTS5 support. Serialize syncs for that path with an exclusive lock shared by all writers. Build on local storage with verified atomic replacement semantics. On multiple app hosts, use a single writer for any shared active file or build and activate separately per host under deployment orchestration.
2. Discover installed concrete data packs. Read each manifest, check its schema and scope, resolve allowed relative files within the pack directory, and verify their SHA-256 digests. Open pack databases read-only. Reject incompatible inputs, invalid or missing manifests, unsafe paths, source DBs with uncommitted sidecar state, incompatible schemas, and conflicting scopes. Reports should identify the failed pack and reason without exposing deployment paths or credentials to HTTP consumers.
3. Compute a deterministic fingerprint of the installed selection, including sorted pack names, versions, file digests, the target schema, and the version of the build rules. If the existing managed database is readable and matches, report a successful no-op. The result should be independent of dependency installation order.
4. Import the documented data fields into a new staging file beside the configured active database. Build the schema and search indexes using GeoLookup's own SQL and normalization. Validate complete same-country parent chains, foreign keys, indices, declared data types, and boundary structure, plus cross-pack UUID collisions and compatible shared ancestors. Read geometry as data. Use streamed or bounded batches as needed when a representative full-size build demonstrates pressure on memory. The current provisioning API takes arrays and is the baseline for behavior, so a larger build must preserve its search and validation semantics. [Current SQLite builder](https://github.com/moztopia/moztopia-geolookup/blob/0.9.0/src/Data/SqliteDataset.php) · [SQLite schema](https://github.com/moztopia/moztopia-geolookup/blob/0.9.0/database/schema.sql)
5. Store managed status and the installed manifest summary in the same staging database. Verify the closed, standalone file with SQLite integrity and foreign-key checks plus representative lookup queries. A committed database that depends on separate WAL files is unsuitable as the handoff artifact. [SQLite verification pragmas](https://www.sqlite.org/pragma.html) · [SQLite WAL documentation](https://www.sqlite.org/wal.html)
6. Recheck inputs if the app's installed packages can change during the build. The deployment procedure runs Composer and sync sequentially and avoids mutating the current release's `vendor` directory in place. Atomically replace the managed active file only after the build succeeds. Keep the old file available through the app's deployment rollback policy. Release the lock and report activation. The host can then restart long-lived processes to open the replacement. [Laravel queue worker deployment](https://laravel.com/docs/13.x/queues#queue-workers-and-deployment)

This deliberately uses one active SQLite file so existing search ordering, pagination, UUID lookup, and cross-border reverse lookup work against a single consistent snapshot. The installed pack inventory belongs inside the same active file so it cannot drift from the data during a failed or interrupted write. If the filesystem cannot safely replace an open SQLite database, fail activation and use a deployment flow that prepares the file in a fresh release directory before switching traffic.

### Existing data, empty selections, and failures

| Situation | Expected behavior |
| --- | --- |
| First sync with installed packs and an unused destination | Build, validate, and activate a managed database. |
| Same installed pack versions and matching contents | Exit successfully with a no-change report. |
| One pack updated or removed | Rebuild the active database from the current selection. Preserve the IDs and versions from retained packs. |
| Last pack removed from a managed database | Activate a valid empty database. Searches and coordinate lookups return empty results. A removed UUID follows the normal place-not-found behavior. |
| Empty selection and no existing database | Report that there is nothing to sync. The runtime keeps the behavior for an absent dataset. |
| Existing database with no management metadata | With an empty selection, report a no-op. With a nonempty selection, fail clearly and tell the operator to set an unused destination before running sync. Both paths preserve the host-provisioned file. |
| Invalid data, disk full, lock contention, or interrupted build | Return a failure and preserve the previous active file. A failed build can clean up its own staging file. A later run may remove abandoned staging files under the same lock after verifying their ownership. |
| Process exits just after activation | Check the inventory in the active file. Rerunning sync verifies the already-activated selection or completes the build if the previous generation is still active. |
| Unreadable active database | Report the problem explicitly. A file whose ownership cannot be verified must be preserved. The operator can restore a known-good copy or configure a new destination. |

`0` indicates a successful activation or no-op. A nonzero status prevents a normal deployment from advancing. Output reports the selected pack names and versions, whether a replacement was activated, and any action required. An example successful run is shown below.

```text
Selected datasets
  TH     moztopia/geolookup-data-th     1.0.1
  US-OK  moztopia/geolookup-data-us-ok  1.2.0

Activated the GeoLookup database for 2 installed packs.
Restart long-lived application workers to open the new database.
```

Sync uses the runtime's existing database configuration. To migrate a host-provisioned dataset to managed packs, first save the existing file and record its path. Set `geolookup.database` to an unused application-writable path using the host's normal configuration process. Refresh cached configuration if applicable. Verify the selected packs cover the places the app uses before directing traffic to the managed database. Returning to the original file path is an app-controlled migration rollback. [Current dataset configuration](https://github.com/moztopia/moztopia-geolookup/blob/0.9.0/config/geolookup.php) · [Current local dataset workflow](Installation#provision-a-local-dataset)

## Operator examples

### Select, add, upgrade, and remove packs

Once the relevant archives are available through Composer, a Thai app can start with Thailand and add countries later. Run the commands from the consuming Laravel app. Run sync after the package changes for each deployment are in place.

```bash
composer require 'moztopia/geolookup:^1.0' 'moztopia/geolookup-data-th:^1.0'
php artisan moztopia:geolookup:sync

composer require 'moztopia/geolookup-data-my:^1.0'
php artisan moztopia:geolookup:sync

composer update moztopia/geolookup-data-th
php artisan moztopia:geolookup:sync

composer remove moztopia/geolookup-data-my
php artisan moztopia:geolookup:sync
```

Review the consuming application's `composer.lock` diff before deploying. The lockfile records both the code package and pack versions. A partial update requests the named package update. Review any dependency changes the solver also needed. For a scoped U.S. installation, the consuming app would require `moztopia/geolookup-data-us-ok` once that pack exists and use the same command. Upgrading from an Oklahoma-only release to a nationwide release changes dependency selection and preserves IDs for Oklahoma entities carried forward. [Composer install and lockfile behavior](https://getcomposer.org/doc/01-basic-usage.md#installing-from-composer-lock) · [Composer partial updates](https://getcomposer.org/doc/03-cli.md#update-u-upgrade)

### Production deployment

1. Install the application release's locked production dependencies in its deployment directory. Make the configured database destination writable by the deploy process and readable by the application. Budget disk for installed pack archives or extracted files, the current database, the staging database, SQLite temporary work, and any retained rollback copy.
2. Apply the release's Laravel configuration before syncing so the command and runtime resolve the same database path. Run sync and treat a nonzero exit as a failed deployment. Run lookup smoke checks against the new generation. For example, search a known Thai alias, retrieve a saved UUID, and verify a removed country is absent from a country-filtered search after its pack is removed.
3. Switch traffic to the verified release or complete the host's approved activation procedure. Gracefully reload applicable long-lived workers, such as queue workers or Octane, after the replacement. Logs should show the pack versions in service. On a multi-replica deployment, confirm every replica has activated the expected inventory before declaring the rollout complete. [Laravel deployment](https://laravel.com/docs/13.x/deployment) · [Queue restart guidance](https://laravel.com/docs/13.x/queues#queue-workers-and-deployment)

```bash
composer install --no-dev --prefer-dist --no-interaction
php artisan config:cache
php artisan moztopia:geolookup:sync
```

If verification fails before traffic moves, keep serving the prior application release. If a problem appears after activation, redeploy the previous app release with its previous `composer.lock`, run sync with its compatible engine and packs, and repeat reloads and smoke checks. A deployment system that retains a previous validated database can restore it using the same safe replacement procedure after confirming compatibility. Match the engine, configuration, manifest selection, and database generation in any rollback.

| Symptom | Check and recovery |
| --- | --- |
| Composer cannot find a pack | Confirm the pack was published and that the consuming app declares the catalog if required. Check the requested version and engine constraint. |
| Sync reports a checksum mismatch | Reinstall the exact locked pack from the trusted distribution source and verify its published checksum. Hold the deployment if the mismatch persists. |
| A place disappears after an update | Compare pack coverage and release notes, then trace its prior UUID and source ID. Determine whether the source retired the entity or the importer regressed. Roll back if required by the app's workflow. |
| Some workers return older data | Confirm the deployed lockfile, active file metadata, and configured path on each host. Reload long-lived readers and repeat the same lookup on each replica. |
| Build fails partway | Confirm that the previous database still serves lookups. Check free disk, lock ownership, and pack validity before rerunning sync. |

## Verification and delivery

### Acceptance before a code release

| Test | Evidence to retain |
| --- | --- |
| Composer resolution and offline sync | Install two fixture archives of different scopes into a clean Laravel consumer from a local catalog. Reproduce the install from its lockfile and sync with upstream network access unavailable. |
| Add, update, remove, and repeat | Add a country, add a regional pack, update only one pack, remove one, then remove the last. Show the expected search coverage, unchanged retained UUIDs, and an idempotent second sync. |
| Overlapping selection | Combine two neighboring regional fixture packs. Deduplicate identical ancestors, reject conflicting definitions, and verify a whole-country plus overlapping regional selection fails safely. |
| Lookup parity | Verify ranking, pagination, hierarchy, saved UUIDs, HTTP/PHP parity, and ambiguous boundary matches across selected packs. Verify partial or absent polygon coverage produces the existing boundary behavior. |
| Integrity and activation | Exercise bad hashes, unsupported schema, malformed geometry, missing parents, duplicate identifiers, concurrent sync, a failed replacement, interrupted staging, and an unmanaged existing database. Check the previous active file after each failure. |
| Supported host runtime | Run strict Composer validation, Pest, and Pint and exercise the normal package entry points with the supported Laravel and PHP versions. Verify deployment with cached configuration and a long-lived reader where applicable. |
| Representative scale | Measure compressed size, extracted size, peak disk and memory, sync time, and lookup latency for a realistic country dataset and at least one regional slice. Use the results to decide where smaller packages save meaningful deployment cost. |
| Real pack release | Record exact source editions, license and attribution evidence, claimed capabilities, sample lookup verification, stable ID checks, and the verified archive checksum. Test installation from the published catalog before advertising availability. |

### Work sequence

1. Finalize the sync and pack acceptance criteria on the existing installer work item. Preserve the published 0.x maintenance line before 1.x work enters `develop`. Use the existing GeoLookup Project and review flow. [Installer issue #15](https://github.com/moztopia/moztopia-geolookup/issues/15) · [GeoLookup Project #58](https://github.com/orgs/moztopia/projects/58)
2. Build the pack contract and sync end to end with synthetic country and regional fixtures. Prefer a Thailand-shaped fixture and an Oklahoma-shaped fixture because both are useful coverage examples and they exercise different hierarchies. Keep fixtures visibly synthetic.
3. Build one real importer and validate two upstream snapshots to test UUID continuity. Thailand is the proposed first source pilot. Run a U.S. nationwide versus regional measurement and record the result before committing to a regional package catalog. Continue EU, Southeast Asian, and Australian source work through their coverage issues. [Thailand issue #2](https://github.com/moztopia/moztopia-geolookup/issues/2) · [U.S. issue #4](https://github.com/moztopia/moztopia-geolookup/issues/4) · [EU issue #5](https://github.com/moztopia/moztopia-geolookup/issues/5) · [Australia issue #6](https://github.com/moztopia/moztopia-geolookup/issues/6)
4. Verify the code release and the first cleared pack set through the production-shaped Composer workflow. Release the engine as `1.0.0` Ptolemy after the release review and normal promotion. Publish each cleared dataset on its own cadence. Advertise the tested coverage and publishable artifacts in the installation and data guides when they are available. [Development and validation](Development) · [Release-name tracking](https://github.com/moztopia/moztopia-geolookup/issues/29)

## Review decisions

1. Which real packs are required on Ptolemy launch day? The proposal starts the release gate with one cleared pack and uses fixtures to prove multi-pack behavior. Coverage in the other priority regions can follow independently.
2. Which Composer catalog should host the production data packages? The artifact contract can be tested locally before choosing the public registry and storage.
3. Which geographies justify regional distribution? Use download and sync measurements plus the expected app footprint. Oklahoma is a good test of the contract even if nationwide delivery is practical.
4. Is a full rebuild per changed selection adequate for the first release? Review measurements for representative source data before adding incremental replacement or a more complicated runtime lookup model.
5. Does the rollout procedure work for the expected host filesystems and long-lived processes? Confirm the safe activation and rollback path in a real consumer deployment before publishing it as supported.

[Documentation home](Home)

by-dolly
