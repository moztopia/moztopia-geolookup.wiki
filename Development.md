# Development and validation

Run checks from the package checkout using a compatible PHP/Composer runtime:

```bash
composer install
composer validate --strict
composer test
composer lint
```

## Consumer smoke checks

Execute `php tests/Consumer/verify.php /path/to/consumer` after installing the package through a Composer path repository in an actual Laravel application. This script executes checks; it is not reference-only code. It boots the consumer's console kernel and verifies discovery plus host-relative configuration without manually registering the provider.

The normal Pest suite does not create applications or perform network requests. Use the ignored `build/consumer/` folder for the disposable application, outside the test-discovery tree.

Execute `php tests/Consumer/verify-api.php /path/to/disposable-consumer` for the HTTP smoke check. This second script requires the opt-in routes enabled and the explicit `tests/Fixtures/Locations` dataset provisioned in that disposable application; its coordinates are synthetic. It dispatches requests through Laravel's HTTP kernel without starting a server. Repeat after `php artisan config:cache` and `php artisan route:cache` to verify cached consumption, including API-root YAML discovery. Never install these synthetic geometries into a production dataset.

Run matrix checks sequentially or in isolated copies: configuration-publication tests write to Testbench's disposable application directory. Generated clients and dependencies belong in ignored build output, and lockfiles remain untracked.

## Validation evidence

Release 0.9.0 (Leif): 46 tests/158 assertions on Laravel 13.43.0/Testbench 11/PHP 8.4.27; Pint, strict Composer validation, OpenAPI validation and real Laravel consumer upgrade/HTTP checks passed. The public VCS tag was also installed as a Composer ZIP archive at exact reference `a379ff39a2e0215e8d51257498af20d7f238c74b`; the archived package passed the consumer HTTP checks. This release aligns version/name metadata while preserving the 0.3.0 lookup behavior.

Source 0.3.0: Laravel 12.73.0/Testbench 10 and Laravel 13.43.0/Testbench 11 on PHP 8.4.27 each passed 46 tests/158 assertions, including root discovery with and without a trailing slash, disabled routing, missing data and host middleware. Strict Composer validation and Pint passed. A real Laravel 13 consumer upgraded through Composer path installation passed before and after configuration/route caching.

Historical source 0.2.0: Laravel 12.73.0/Testbench 10 and Laravel 13.43.0/Testbench 11 each passed 43 tests/135 assertions on PHP 8.4.27 and 8.5.12. See the [SDK guide](Client-SDKs) for client-specific validation evidence.

## Source version and integration

`main` is the repository default and release branch. Issue PRs continue to target `develop`. The owner explicitly authorized the first main promotion; future main promotions still require owner authorization.

The source version is `VERSION`, with matching immutable numeric Git tags. The persistent human release name is stored separately in `RELEASE_NAME`. Promotion preserves the tested numeric tag; the main merge must have the same released Git tree. Composer consumers resolve Git versions rather than an embedded Composer version. No runtime server is required for package or consumer-kernel tests.

## Contributing and security

Use focused issue branches and pull requests to `develop`, include consumer-contract tests and keep usage docs current. Keep credentials and acquired raw data out of source. Discuss contributions respectfully; maintainers may remove abusive content. Use GitHub private vulnerability reporting when available for sensitive findings; no separate security contact is configured. Dataset coverage and licensing remain tracked in [GeoLookup](https://github.com/orgs/moztopia/projects/58).

[Documentation home](Home)

by-dolly
