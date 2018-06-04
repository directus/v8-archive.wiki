## Overview

- `/bin` – All Directus-specific script files to use it on the command line, such as running tests and install directus.
- `/config` – Database Configuration
- [`/docs`](#documentation) API Reference & Documentation
- `/logs` – Error & Access Logs
- [`/migrations`](#migrations-and-seeders) Database Migrations & Seeders for version upgrades
- `/public` – The entry point of the API (index.php) and public files, such as assets, uploads, and extensions.
- [`/src`](#core) – Core Codebase
- `/tests` Response & Code Tests


## Core

All the core code written in PHP.

- Endpoint controllers are in `/src/endpoints`
- Function helpers are in `/src/helpers`
- Core libraries are in `/src/core/Directus`
- `web.php` is the http/web entry-point bootstrap

### Dependencies

See [`composer.json`](https://github.com/directus/api/blob/master/composer.json) file for all the dependencies.

## Tests

There are two types of tests: testing the API http response (actual requests) and code testing using PHPUnit.

## Migrations and Seeders

The migration files are created using [Phinx](https://phinx.org).

**Migrations** are a way to define a database schema programmatically, making it easier to make and apply changes.

**Seeders** are a way to insert data into tables.

## Documentation

Documentation is generated using [VuePress](https://vuepress.vuejs.org).