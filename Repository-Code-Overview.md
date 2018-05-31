## Overview

- Core code are in `src` directory.
- Tests are in `tests` directory.
- Migrations/Seeder are in `migrations` directory.
- The documentation are in `docs` directory.

## Core

All the core code written in PHP.

- Endpoints controllers are in `src/endpoints` directory.
- Function helpers are in `src/helpers` directory.
- Core libraries in `src/core/Directus`
- `web.php` is the http/web entry-point bootstrap.

### Dependencies

See [`composer.json`](https://github.com/directus/api/blob/master/composer.json) file for all the dependencies.

## Tests

Tests are done in two way, testing the API http response (real requests) and code testing using PHPUnit.

## Migrations/Seeder

The migrations files are created using [Phinx](https://phinx.org).

Migrations are a way to define a database schema programmatically, making it easier to make and apply changes.

Seeder are a way to insert data into tables.

## Documentation

Documentation are generated using [VuePress](https://vuepress.vuejs.org).