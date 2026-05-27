# Contributing

BerlinDB welcomes issues, pull requests, tests, and documentation improvements.

## Development Setup

```bash
composer install
bin/run-tests.sh
```

See [Testing and Tooling](Testing-and-Tooling) for more detail.

## Good Issues

Useful issues usually include:

- the affected object or area
- a short reproduction
- expected behavior
- actual behavior
- relevant schema, query args, or SQL
- WordPress, PHP, and BerlinDB versions

## Pull Requests

Pull requests should include focused tests when behavior changes.

Prefer small, direct changes that match the existing object boundaries:

- table lifecycle changes in `Table`
- schema structure changes in `Schema`, `Column`, or `Index`
- query behavior in `Query`, parsers, or operators
- database abstraction changes in adapters and the `Connection` interface

## Coding Standards

The repository includes PHPCS and PHPStan configuration. Run the relevant tooling before opening a pull request when possible.
