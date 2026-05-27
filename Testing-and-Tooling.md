# Testing and Tooling

BerlinDB includes integration tests that run against WordPress and MariaDB.

## Docker Test Runner

Use the repository script:

```bash
bin/run-tests.sh
```

The script supports PHP, WordPress, MariaDB, and PHPUnit filter options:

```bash
bin/run-tests.sh --help
```

## Manual Docker Command

First run:

```bash
WP_VERSION=6.7 docker compose -f docker-compose-phpunit.yml run --rm php
```

Subsequent runs can skip database creation:

```bash
WP_VERSION=6.7 docker compose -f docker-compose-phpunit.yml run -e SKIP_DB_CREATE=true --rm php
```

Filter tests:

```bash
WP_VERSION=6.7 docker compose -f docker-compose-phpunit.yml run \
	-e SKIP_DB_CREATE=true \
	-e PHPUNIT_ARGS="--filter QueryCrudTest" \
	--rm php
```

## PHPUnit

Configuration lives in `phpunit.xml`.

Tests are grouped by object family:

- `tests/Database/Column`
- `tests/Database/Index`
- `tests/Database/Operators`
- `tests/Database/Parsers`
- `tests/Database/Query`
- `tests/Database/Row`
- `tests/Database/Schema`
- `tests/Database/Table`
- `tests/Database/Traits`

Fixtures live in `tests/Fixtures`.

## PHPStan

```bash
vendor/bin/phpstan analyse --memory-limit=512M
```

Configuration lives in `phpstan.neon`. WordPress stubs live in `phpstan/stubs`.

## PHPCS

PHPCS and WPCS are configured with:

- `phpcs.xml`
- `phpcs.xml.dist`

Run the command appropriate for your local Composer scripts or tooling setup.

## Composer

Composer configures PSR-4 autoloading:

```json
"BerlinDB\\": "src/"
```

Development dependencies include PHPUnit, PHPStan, WPCS, WordPress test utilities, and PHPCS installer tooling.
